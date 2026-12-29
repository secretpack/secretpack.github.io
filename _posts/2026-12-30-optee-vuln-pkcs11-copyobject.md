---
title: "OP-TEE Vulnerability-PKCS#11 C_CopyObject CKA_TRUSTED SO-only Check Bypass"
excerpt: "OP-TEE PKCS#11 TA의 entry_copy_object()는 caller template만 검증하고 상속된 최종 속성 집합에는 creation authorization을 적용하지 않았다. 그 결과 non-SO 클라이언트가 CKA_TRUSTED 객체를 얻을 수 있었던 취약점(GHSA-r36p-794x-62m8)을 분석한다."
date: 2026-12-30 00:02:00 +0900
categories:
  - Pwn
tags:
  - Pwn/Exploitation
toc: true
toc_label: "목차"
toc_sticky: true
---

OP-TEE PKCS#11 TA의 객체 복사 경로에서 access control 불일치로 Security Officer(SO)의 권한 경계가 깨지는 취약점을 확인했다. `C_CopyObject`를 처리하는 `entry_copy_object()`는 caller가 넘긴 template에 대해서만 attribute modification check를 수행한다. 원본 객체에서 상속된 속성을 포함한 **최종 객체**에는 creation authorization을 적용하지 않는다. 그 결과 non-SO 클라이언트가 SO 전용 속성인 `CKA_TRUSTED=TRUE`를 가진 객체를 얻을 수 있고, 이 속성에 의존하는 `CKA_WRAP_WITH_TRUSTED` 정책도 영향을 받는다.

이 취약점은 OP-TEE 4.12.0에서 수정되었다. 이 글은 시리즈의 두 번째 글이다.

1. [PKCS#11 `C_GenerateKey` Login Check Bypass]({% post_url 2026-12-30-optee-vuln-pkcs11-generatekey %})
2. **PKCS#11 `C_CopyObject` CKA_TRUSTED SO-only Check Bypass (this article)**
3. [`virt_next_guest()` Iterator Bug Secure World DoS]({% post_url 2026-12-30-optee-vuln-virt-next-guest %})

> 코드는 제보 시점의 `optee_os` master(`995fe5808`, 2026-08-20) 기준이다.

## 1. Vulnerability Overview

| Item | Description |
|---|---|
| Advisory | [GHSA-r36p-794x-62m8](https://github.com/OP-TEE/optee_os/security/advisories/GHSA-r36p-794x-62m8) |
| Component | PKCS#11 TA (`CFG_PKCS11_TA=y`) |
| Vulnerable Function | `entry_copy_object()` — `ta/pkcs11/src/object.c` |
| CWE | CWE-269 Improper Privilege Management, CWE-284 Improper Access Control |
| CVSS v3.1 | 4.4 Medium — `AV:L/AC:L/PR:L/UI:N/S:U/C:L/I:L/A:N` |
| Affected / Fixed | 3.13.0 – 4.11.x / 4.12.0 |

## 2. Technical Background

### 2.1. Security Invariant: `CKA_TRUSTED`

PKCS#11은 `CKA_TRUSTED=TRUE`를 설정할 수 있는 주체를 SO 또는 token initialization application으로 제한한다. 이 속성은 `CKA_WRAP_WITH_TRUSTED`의 신뢰 근거로 쓰인다. `CKA_WRAP_WITH_TRUSTED=TRUE`인 키는 trusted wrapping key로만 wrap(export)할 수 있다.

```c
/* ta/pkcs11/src/processing.c — entry_wrap_key() */
	if (get_bool(key->attributes, PKCS11_CKA_WRAP_WITH_TRUSTED) &&
	    !get_bool(wrapping_key->attributes, PKCS11_CKA_TRUSTED)) {
		DMSG("Wrap with trusted not satisfied");
		rc = PKCS11_CKR_KEY_NOT_WRAPPABLE;
		goto out;
	}
```
*Listing 1. Trusted wrapping key validation.*

`entry_wrap_key()`는 wrapping key의 `CKA_TRUSTED` **값만** 본다. 그 값을 누가 설정했는지는 확인하지 않는다. 이 검사는 다음 invariant가 모든 생성·변경 경로에서 유지된다는 전제 위에서만 안전하다.

> **Invariant.** `CKA_TRUSTED=TRUE`인 객체는 SO session에서만 생성되거나 설정된다.

### 2.2. Creation Authorization vs. Modification Check

PKCS#11 TA에는 이 invariant를 지키는 검사가 두 종류 있다.

```c
/* ta/pkcs11/src/pkcs11_attributes.c */
enum pkcs11_rc check_created_attrs_against_token(struct pkcs11_session *session,
						 struct obj_attrs *head)
{
	...
	if (get_bool(head, PKCS11_CKA_TRUSTED) &&
	    !pkcs11_session_is_so(session)) {
		DMSG("Can't create trusted object");
		return PKCS11_CKR_KEY_FUNCTION_NOT_PERMITTED;
	}

	if (get_bool(head, PKCS11_CKA_TOKEN) &&
	    !pkcs11_session_is_read_write(session)) {
		DMSG("Can't create persistent object");
		return PKCS11_CKR_SESSION_READ_ONLY;
	}

	return PKCS11_CKR_OK;
}
```
*Listing 2. Creation authorization — validates the attribute set of the object to be created.*

```c
/* ta/pkcs11/src/pkcs11_attributes.c — attr_is_modifiable_secret_key() */
	/* Change in CKA_TRUSTED can only be done by SO */
	case PKCS11_CKA_TRUSTED:
		return pkcs11_session_is_so(session);
```
*Listing 3. Modification check — validates each attribute the caller asks to change.*

두 검사는 서로 다른 질문에 답한다. Listing 2는 "이 **최종 상태**의 객체를 이 session이 만들어도 되는가"를 묻는다. Listing 3은 "이 **속성**을 이 session이 바꿔도 되는가"를 묻는다. 속성을 바꾸지 않고 **물려받는** 경로에서는 두 질문의 답이 달라질 수 있다.

## 3. Root Cause Analysis

### 3.1. Copy Path Data Flow

`C_CreateObject`, `C_GenerateKey`, `C_GenerateKeyPair`, `C_DeriveKey`/`C_UnwrapKey`는 모두 `create_object()` 직전에 Listing 2를 최종 속성 집합에 적용한다. `C_CopyObject`만 예외다([앞 글]({% post_url 2026-12-30-optee-vuln-pkcs11-generatekey %})의 Figure 1 참고). 복사 경로의 데이터 흐름은 Figure 1과 같다.

![entry_copy_object()의 데이터 흐름 — 원본 객체와 템플릿은 각각 검사되지만, 원본 속성을 상속한 head_new에는 check_created_attrs_against_token()이 적용되지 않은 채 create_object()로 전달된다](/assets/images/optee-pkcs11-copyobject-flow.svg){: .align-center .diagram}
*Figure 1. Validated attribute sets vs. the attribute set used to create the object.*

```c
/* ta/pkcs11/src/object.c — entry_copy_object() */

	/* [Source object validation] — obj->attributes */
	rc = check_access_attrs_against_token(session, obj->attributes);
	...
	if (!object_is_copyable(obj->attributes)) {
		rc = PKCS11_CKR_ACTION_PROHIBITED;
		goto out;
	}

	/* [Modification check] — head: caller-supplied template only */
	rc = create_attributes_from_template(&head, template, template_size,
					     NULL, function,
					     PKCS11_CKM_UNDEFINED_ID,
					     PKCS11_CKO_UNDEFINED_ID);
	...
	rc = check_attrs_against_modification(session, head, obj, function);
	if (rc)
		goto out;
	...
	/* [Final object construction] — head_new: inherits every source attribute */
	template_size = sizeof(*obj->attributes) + obj->attributes->attrs_size;
	head_new = TEE_Malloc(template_size, TEE_MALLOC_FILL_ZERO);
	...
	TEE_MemMove(head_new, obj->attributes, template_size);	/* ① */

	rc = modify_attributes_list(&head_new, head);		/* ② */
	if (rc)
		goto out;

	rc = set_check_value_attr(&head_new);
	if (rc)
		goto out;

	/* MISSING: check_created_attrs_against_token(session, head_new) */
	rc = create_object(session, head_new, &obj_handle);		/* ③ */
```
*Listing 4. `entry_copy_object()` (excerpt).*

### 3.2. Validation Target Mismatch

`check_attrs_against_modification()`의 순회 범위는 `head->attrs_size`, 즉 **caller template**이다.

```c
/* ta/pkcs11/src/pkcs11_attributes.c — check_attrs_against_modification() */
	cur = (char *)head + sizeof(struct obj_attrs);
	end = cur + head->attrs_size;

	for (; cur < end; cur += len) {
		...
		/* Check 2 - Is attribute modifiable */
		if (!attribute_is_modifiable(session, &cli_ref, obj, class,
					     function))
			return PKCS11_CKR_ATTRIBUTE_READ_ONLY;
		...
	}
```
*Listing 5. The modification check iterates only over the caller template.*

따라서 결과는 template에 `CKA_TRUSTED`를 넣었는지에 따라 갈린다.

| Caller template | Modification check | `head_new` | Result |
|---|---|---|---|
| `{ CKA_TRUSTED = TRUE }` | Listing 3에서 거부 | — | `CKR_ATTRIBUTE_READ_ONLY` |
| `{ CKA_LABEL = "x" }` | 검사할 `CKA_TRUSTED` 없음 | `CKA_TRUSTED = TRUE` (상속) | **trusted copy 생성** |

`CKA_TRUSTED`를 template로 **직접 설정하는** 경로는 막혀 있다. 하지만 이 속성을 **생략하면** ① `TEE_MemMove`가 원본의 값을 그대로 복제하고, ② `modify_attributes_list()`는 template에 있는 속성만 덮어쓴다. ③에서는 아무것도 검사하지 않는다.

요약하면 이 문제는 검증 대상(`head`)과 생성 대상(`head_new`)이 서로 다른 **validation target mismatch**다. 개별 검사 함수가 잘못 구현된 것이 아니라, 객체 생성 경로에 필요한 authorization이 빠진 inconsistent enforcement 문제다.

### 3.3. Preconditions

- SO가 `CKA_TRUSTED=TRUE`를 설정한 객체가 token에 존재한다.
- 그 객체가 `CKA_COPYABLE=TRUE`이다(PKCS#11 default).
- 공격자 session에서 접근할 수 있다. 로그인하지 않은 session이면 원본이 public object여야 하고, User session이면 private object도 가능하다.

공유 trust anchor나 wrapping key를 SO가 미리 provisioning하는 것은 `CKA_WRAP_WITH_TRUSTED`를 운용하는 token의 정상 구성이다.

## 4. Proof of Concept

제보에는 OP-TEE xtest 형식의 regression test를 첨부했다. SO가 copyable key에 `CKA_TRUSTED`를 설정한 뒤 logout하고, non-SO 상태에서 `CKA_TRUSTED`를 생략한 template로 복사해 사본의 속성을 확인한다.

```c
/* xtest pkcs11 1031 (excerpt) */
	CK_ATTRIBUTE set_trusted[] = {
		{ CKA_TRUSTED, &(CK_BBOOL){CK_TRUE}, sizeof(CK_BBOOL) },
	};
	/* Non-SO copy template deliberately omits CKA_TRUSTED */
	CK_ATTRIBUTE copy_template[] = {
		{ CKA_LABEL, (CK_UTF8CHAR_PTR)cp_label, sizeof(cp_label) - 1 },
	};

	/* SO marks a public copyable AES key (CKA_WRAP=TRUE) as trusted */
	rv = C_CreateObject(session, src_template, ARRAY_SIZE(src_template),
			    &src_hdl);
	rv = C_Login(session, CKU_SO, test_token_so_pin,
		     sizeof(test_token_so_pin));
	rv = C_SetAttributeValue(session, src_hdl, set_trusted,
				 ARRAY_SIZE(set_trusted));
	ADBG_EXPECT_CK_OK(c, C_Logout(session));

	/* Non-SO (logged-out) copy */
	rv = C_CopyObject(session, src_hdl, copy_template,
			  ARRAY_SIZE(copy_template), &copy_hdl);
	rv = C_GetAttributeValue(session, copy_hdl, get_trusted,
				 ARRAY_SIZE(get_trusted));

	/* Secure behaviour: a non-SO caller must not obtain CKA_TRUSTED */
	ADBG_EXPECT_COMPARE_UNSIGNED(c, g_trusted, ==, CK_FALSE);
```
*Listing 6. Security regression test.*

취약 버전에서는 `C_CopyObject`가 성공하고 사본의 `CKA_TRUSTED`가 `CK_TRUE`이므로 마지막 assertion이 실패한다. 패치 후에는 `C_CopyObject` 자체가 `CKR_KEY_FUNCTION_NOT_PERMITTED`로 거부된다. 따라서 upstream regression test로 쓰려면 copy 성공을 전제한 부분을 고치고, **거부도 정상 동작으로 처리**해야 한다.

## 5. Security Impact

**SO boundary violation.** 로그인하지 않은 session과 `CKU_USER` session 모두 SO 전용 속성을 가진 객체를 얻을 수 있다. 이는 위 invariant의 직접적인 위반이다(I:L).

**Key wrapping policy.** 세탁된 사본은 Listing 1의 조건을 그대로 통과한다. 따라서 `CKA_WRAP_WITH_TRUSTED=TRUE`로 보호된 키를 non-SO 클라이언트가 wrap해 export할 수 있다(C:L). 이 영향은 `entry_wrap_key()`의 trust dependency에서 도출한 것이고, 성립하려면 추가 조건이 필요하다. 대상 키에도 `check_access_attrs_against_token()`이 적용되므로, private key라면 User session이 필요하다. 실제 confidentiality impact는 wrapping key와 대상 키의 속성(`CKA_SENSITIVE`, `CKA_EXTRACTABLE` 등), 그리고 사용하는 mechanism에 따라 달라진다.

**Threat model.** 공격자는 SO 권한이 없고 표준 PKCS#11 명령만 쓰는 untrusted Normal World CA다. malicious TA를 요구하지 않으므로 OP-TEE Security Scope상 in-scope이며, 앞서 공개된 GHSA-4qww-fw8c-64mg와 같은 공격자 모델이다.

## 6. Patch Analysis

```diff
--- a/ta/pkcs11/src/object.c
+++ b/ta/pkcs11/src/object.c
@@ enum pkcs11_rc entry_copy_object(struct pkcs11_client *client, uint32_t ptypes,
-	/* Only session objects can be modified during a read-only session */
-	if (object_is_token(obj->attributes) &&
-	    !pkcs11_session_is_read_write(session)) {
-		DMSG("Can't modify persistent object in a RO session");
-		rc = PKCS11_CKR_SESSION_READ_ONLY;
-		goto out;
-	}
-
...
@@ enum pkcs11_rc entry_copy_object(struct pkcs11_client *client, uint32_t ptypes,
 	rc = modify_attributes_list(&head_new, head);
 	if (rc)
 		goto out;
 
+	/* Created object attribute must match th token and session state */
+	rc = check_created_attrs_against_token(session, head_new);
+	if (rc)
+		goto out;
+
 	/* Set key check value attribute */
 	rc = set_check_value_attr(&head_new);
```
*Listing 7. Fix.*

패치는 누락된 SO check를 추가하는 데 그치지 않고, 복사 연산의 **authorization target을 재정의**한다.

| | Before | After |
|---|---|---|
| Validation target | Source object (`obj->attributes`) | Destination object (`head_new`) |
| SO authorization (`CKA_TRUSTED`) | Missing | Enforced |
| Persistent object policy (`CKA_TOKEN`) | 원본이 token object인가 | 사본이 token object인가 |

기존 RO session 검사는 **원본**의 `CKA_TOKEN`을 기준으로 했다. 패치 후에는 `check_created_attrs_against_token()`이 **사본**의 `CKA_TOKEN`을 같은 정책으로 검사하므로 기존 검사는 중복이 되어 제거되었다. 결과적으로 복사 경로는 다른 생성 경로와 같은 authorization policy를 적용받는다.

제보 시에는 `create_object()` 직전에 같은 검사를 추가하는 수정을 제안했다. 메인테이너는 이를 `set_check_value_attr()` 앞에 배치하고 중복 검사를 정리했다. 결함은 복사 기능을 도입한 `bc09507c8641`("Add support for copying objects", 3.13.0)부터 존재했다.

## 7. Disclosure Timeline

| Date | Event |
|---|---|
| 2026-08-25 | Report (PoC, fix patch 포함) |
| 2026-11-03 | Security issue / severity confirmed |
| 2026-12-11 | Fix and advisory published |

검토와 패치를 진행해 준 OP-TEE 메인테이너 Etienne Carriere와 리뷰어 Rouven Czerwinski께 감사드린다.

## 8. Conclusion

복사, 상속, 병합처럼 기존 데이터에서 새 상태를 만드는 연산에서는 입력 검증과 최종 상태 검증을 구분해야 한다. 또 하나의 invariant가 깨지면, 그것을 전제로 한 다른 보안 메커니즘(`CKA_WRAP_WITH_TRUSTED`)까지 함께 무력화된다.

> Validating an attribute modification is not equivalent to authorizing the final object state.

다음 글에서는 PKCS#11을 벗어나, NS virtualization 구성의 OP-TEE core에서 발생한 [`virt_next_guest()` 반복자 버그]({% post_url 2026-12-30-optee-vuln-virt-next-guest %})를 다룬다.

## References

- [GHSA-r36p-794x-62m8](https://github.com/OP-TEE/optee_os/security/advisories/GHSA-r36p-794x-62m8)
- [GHSA-4qww-fw8c-64mg (PKCS#11 logout)](https://github.com/OP-TEE/optee_os/security/advisories/GHSA-4qww-fw8c-64mg)
- [OP-TEE Security Scope](https://optee.readthedocs.io/en/latest/general/security_scope.html)
- [OP-TEE/optee_os](https://github.com/OP-TEE/optee_os)
- [PKCS #11 Cryptographic Token Interface Base Specification v3.1](https://docs.oasis-open.org/pkcs11/pkcs11-spec/v3.1/pkcs11-spec-v3.1.html)
