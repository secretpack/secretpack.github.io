---
title: "OP-TEE Vulnerability-virt_next_guest() Iterator Bug Secure World DoS"
excerpt: "CFG_NS_VIRTUALIZATION 구성의 OP-TEE core에서 guest partition iterator virt_next_guest()가 cursor 대신 입력 인자를 전진시켜, Normal World hypervisor가 S-EL1 panic 또는 Secure World 전체 hang을 일으킬 수 있었던 취약점(GHSA-hqjh-rj5q-8vxx)을 분석한다."
date: 2026-12-30 00:03:00 +0900
categories:
  - Pwn
tags:
  - Pwn/Exploitation
toc: true
toc_label: "목차"
toc_sticky: true
---

OP-TEE의 NS virtualization 구현에서 guest partition iterator `virt_next_guest()`의 skip loop가 cursor `ret`이 아니라 입력 인자 `prtn`을 전진시키는 결함을 확인했다. 이 loop는 teardown 중인 partition(`shutting_down`)을 만났을 때만 실행된다. 그 순간 S-EL1 NULL dereference(core panic)가 일어나거나, `prtn_list_lock`을 쥔 채 exception이 mask된 무한 루프에 빠진다. 후자는 Secure World 전체 hang으로 이어진다. 두 경우 모두 Normal World hypervisor가 표준 FF-A 호출만으로 유발할 수 있고, TA는 관여하지 않는다.

이 취약점은 OP-TEE 4.12.0에서 수정되었다. 

> 코드는 OP-TEE 4.11.0 기준이다. 이 부분은 제보 시점의 master(`a986ad0bf`)와 같다.

## 1. Vulnerability Overview

| Item | Description |
|---|---|
| Advisory | [GHSA-hqjh-rj5q-8vxx](https://github.com/OP-TEE/optee_os/security/advisories/GHSA-hqjh-rj5q-8vxx) |
| Component | OP-TEE core, NS virtualization (`CFG_NS_VIRTUALIZATION=y` only) |
| Vulnerable Function | `virt_next_guest()` — `core/arch/arm/kernel/virtualization.c` |
| CWE | CWE-476 NULL Pointer Dereference, CWE-835 Infinite Loop |
| CVSS v3.1 | 5.6 Medium — `AV:L/AC:H/PR:L/UI:N/S:C/C:N/I:N/A:H` |
| Affected / Fixed | 4.3.0 – 4.11.x / 4.12.0 |

## 2. Technical Background

### 2.1. Guest Partition List

NS virtualization 구성에서 OP-TEE는 게스트 VM마다 guest partition을 만든다. partition은 전역 리스트 `prtn_list`에 연결되고, 이 리스트는 spinlock `prtn_list_lock`이 보호한다.

```c
/* core/arch/arm/kernel/virtualization.c */
static unsigned int prtn_list_lock __nex_data = SPINLOCK_UNLOCK;

struct guest_partition {
	LIST_ENTRY(guest_partition) link;	/* first member: offset 0 */
	struct mmu_partition *mmu_prtn;
	...
	bool got_guest_destroyed;
	bool shutting_down;
	uint16_t id;
	struct refcount refc;
	...
};
```
*Listing 1. Partition list and descriptor.*

### 2.2. Teardown: `shutting_down` Nodes Stay Linked

hypervisor가 `VM_DESTROYED`를 보내면 partition은 두 단계로 제거된다.

```c
/* core/arch/arm/kernel/virtualization.c */
TEE_Result virt_guest_destroyed(uint16_t guest_id)
{
	...
	if (prtn) {
		notif_deliver_atomic_event(NOTIF_EVENT_SHUTDOWN, prtn->id);

		exceptions = cpu_spin_lock_xsave(&prtn_list_lock);
		prtn->shutting_down = true;		/* (1) mark only */
		cpu_spin_unlock_xrestore(&prtn_list_lock, exceptions);

		virt_put_guest(prtn);			/* (2) drop own reference */
	}
	...
}

void virt_put_guest(struct guest_partition *prtn)
{
	if (prtn && refcount_dec(&prtn->refc)) {	/* last reference only */
		...
		exceptions = cpu_spin_lock_xsave(&prtn_list_lock);
		LIST_REMOVE(prtn, link);		/* (3) unlink */
		...
```
*Listing 2. Two-phase partition teardown.*

다른 CPU가 해당 partition의 reference를 쥐고 있으면 (3)은 그 reference가 반납될 때까지 미뤄진다. 따라서 "`shutting_down`이면서 리스트에 연결된 노드"는 refcount 설계가 의도적으로 만드는 **정상 transient state**다. 리스트를 순회하는 코드는 이런 노드를 반드시 건너뛰어야 한다. 예를 들어 `find_guest_by_id_unlocked()`는 `LIST_FOREACH` 안에서 `!prtn->shutting_down` 조건으로 이를 올바르게 처리한다.

### 2.3. `prtn_list_lock` Masks All Exceptions

```c
/* core/include/kernel/spinlock.h */
static inline uint32_t cpu_spin_lock_xsave_no_dldetect(unsigned int *lock)
{
	uint32_t exceptions = thread_mask_exceptions(THREAD_EXCP_ALL);

	cpu_spin_lock(lock);
	return exceptions;
}
```
*Listing 3. Lock acquisition masks IRQ/FIQ on the local CPU.*

이 lock을 쥔 구간에서 무한 루프가 돌면 해당 CPU는 preemption도 interrupt도 받지 못한다. 게다가 게스트가 Secure World에 진입할 때마다 호출되는 `virt_set_guest()` → `virt_get_guest()`가 같은 lock을 잡는다. 따라서 lock이 해제되지 않으면 이후 진입하는 CPU도 차례로 멈춘다.

## 3. Root Cause Analysis

### 3.1. Wrong Loop Variable

```c
/* core/arch/arm/kernel/virtualization.c */
struct guest_partition *virt_next_guest(struct guest_partition *prtn)
{
	struct guest_partition *ret = NULL;
	uint32_t exceptions = 0;

	exceptions = cpu_spin_lock_xsave(&prtn_list_lock);
	if (prtn)
		ret = LIST_NEXT(prtn, link);
	else
		ret = LIST_FIRST(&prtn_list);

	while (ret && ret->shutting_down)
		ret = LIST_NEXT(prtn, link);	/* BUG: should be LIST_NEXT(ret, link) */
	if (ret)
		get_prtn(ret);
	cpu_spin_unlock_xrestore(&prtn_list_lock, exceptions);

	virt_put_guest(prtn);

	return ret;
}
```
*Listing 4. Vulnerable iterator.*

이 iterator는 reference를 넘겨주는 방식으로 동작한다. 다음 노드의 reference를 얻은 뒤 이전 노드(`prtn`)의 reference를 반납한다. 문제는 skip loop 본문이 loop 안에서 변하지 않는 `prtn`을 읽는다는 점이다. `LIST_NEXT(elm, field)`는 `(elm)->field.le_next`로 정의되어 있으므로, 이 본문은 매 반복 같은 값을 계산한다. 결과는 `prtn` 값에 따라 둘로 갈린다(Figure 1).

![virt_next_guest() skip 루프의 두 가지 실패 — Case A는 prtn이 NULL일 때 LIST_NEXT(NULL)로 주소 0을 읽어 panic, Case B는 LIST_NEXT(prtn)이 항상 같은 shutting_down 노드를 돌려줘 락을 쥔 채 무한 루프](/assets/images/optee-virt-next-guest-cases.svg){: .align-center .diagram}
*Figure 1. Two failure modes of the skip loop.*

- **Case A** (`prtn == NULL`, 첫 노드가 `shutting_down`): `LIST_NEXT(NULL, link)`가 `*(NULL + offsetof(link))`를 읽는다. `link`가 첫 멤버이므로 주소는 `0x0`이고, S-EL1 data abort를 거쳐 core panic으로 끝난다.
- **Case B** (`prtn != NULL`, 다음 노드가 `shutting_down`): `LIST_NEXT(prtn, link)`가 매번 같은 `shutting_down` 노드를 반환하므로 loop 조건이 영원히 참이다. 이 loop는 `prtn_list_lock`을 쥐고 exception이 mask된 상태에서 돈다. 그래서 같은 lock을 요구하는 모든 CPU가 멈추고, 마지막 reference 반납(`LIST_REMOVE`)도 불가능해진다.

두 경우를 합치면, 순회가 **어느 위치에 있든** `shutting_down`이면서 리스트에 남은 노드를 만나기만 하면 반드시 실패한다. 그 노드가 첫 노드이면 Case A, 그 외 위치이면 직전 노드가 `prtn`인 호출에서 Case B가 된다.

### 3.2. Reachability

`virt_next_guest()`의 caller는 FF-A notification 정보 조회 핸들러다.

```c
/* core/arch/arm/kernel/thread_spmc.c */
static void handle_notification_info_get(struct thread_smc_1_2_regs *args)
{
	...
	while (true) {
		if (IS_ENABLED(CFG_NS_VIRTUALIZATION)) {
			prtn = virt_next_guest(prtn);
			if (!prtn)
				break;
			guest_id = virt_get_guest_id(prtn);
		}
		nvb = get_notif_vm_bitmap(prtn, guest_id);
		...
		if (!IS_ENABLED(CFG_NS_VIRTUALIZATION) || more_pending_flag)
			break;
	}
	virt_put_guest(prtn);
	...
}
```
*Listing 5. Caller: dispatched for `FFA_NOTIFICATION_INFO_GET_32/64`.*

`FFA_NOTIFICATION_INFO_GET`과 `VM_DESTROYED`는 모두 Normal World hypervisor가 보낼 수 있다. 트리거에 필요한 조건은 Figure 2와 같다. 게스트 X의 호출이 다른 CPU에서 처리 중이어서 X의 reference가 남아 있는 동안 `VM_DESTROYED(X)`를 보내면, X는 `shutting_down` 상태로 리스트에 남는다. 이 window 안에 `FFA_NOTIFICATION_INFO_GET`의 순회가 X에 도달하면 Case A 또는 Case B가 발생한다.

![트리거 조건 — CPU1이 게스트 X의 참조를 쥔 동안 CPU0의 VM_DESTROYED로 X가 shutting_down 상태로 남고, CPU2의 INFO_GET 순회가 X에 닿으면 panic 또는 락 보유 무한 루프가 되어 다른 CPU의 Secure World 진입까지 멈춘다](/assets/images/optee-virt-next-guest-trigger.svg){: .align-center .diagram}
*Figure 2. Trigger window: teardown racing with the FF-A partition walk.*

window의 타이밍을 맞춰야 하므로 AC:H로 평가했다. 다만 window를 여는 쪽과 트리거하는 쪽 모두 hypervisor가 제어한다.

## 4. Proof of Concept

제보에는 buggy loop를 그대로 옮긴 user-space logic PoC를 첨부했다. OP-TEE의 `LIST_*` macro는 BSD `<sys/queue.h>`와 같다. lock과 refcount는 생략했고, Case B를 관측하기 위해 반복 횟수 상한만 추가했다.

```c
/* verbatim buggy loop from virt_next_guest() (lock/refcount elided) */
static struct guest_partition *buggy_virt_next_guest(struct guest_partition *prtn)
{
	struct guest_partition *ret = NULL;
	unsigned long iters = 0;

	if (prtn)
		ret = LIST_NEXT(prtn, link);
	else
		ret = LIST_FIRST(&prtn_list);

	while (ret && ret->shutting_down) {
		ret = LIST_NEXT(prtn, link);		/* <-- THE BUG */
		if (++iters > 100000000UL)
			_exit(42);			/* case B detected */
	}
	return ret;
}

	/* Case A: list = a(shutting_down);          call with prtn = NULL */
	/* Case B: list = a -> b(shutting_down);     call with prtn = &a   */
```
*Listing 6. Logic PoC (excerpt).*

```text
$ ./poc_f2 A
[F2 case A] SIGSEGV: NULL-deref at fault addr (nil) (== NULL + offsetof(guest_partition, link)=0) -> S-EL1 core panic
$ ./poc_f2 B
[F2 case B] INFINITE LOOP confirmed: 100000001 iterations, ret never advances (LIST_NEXT(prtn) is constant) -> prtn_list_lock held forever -> secure-world hang
```

`CFG_NS_VIRTUALIZATION` 빌드와 hypervisor 하네스를 이용한 end-to-end 재현은 수행하지 않았다. buggy loop가 원본과 동일하다는 점과 Normal World에서 해당 loop까지의 source-level reachability를 근거로 메인테이너가 이슈를 확인했다.

## 5. Security Impact

- **Case A:** S-EL1 core panic
- **Case B:** exception이 mask된 상태로 `prtn_list_lock`을 쥔 livelock → Secure World 전체 hang

두 경우 모두 Secure World를 공유하는 **모든 게스트**의 가용성을 잃게 한다. 이는 `CFG_NS_VIRTUALIZATION`이 보장하려는 cross-guest isolation을 위반한다. Normal World의 행위로 S-EL1이 멈추므로 Scope는 Changed다. 쓰기 primitive나 정보 노출은 없다(C:N/I:N).

## 6. Patch Analysis

```diff
--- a/core/arch/arm/kernel/virtualization.c
+++ b/core/arch/arm/kernel/virtualization.c
@@ struct guest_partition *virt_next_guest(struct guest_partition *prtn)
 	while (ret && ret->shutting_down)
-		ret = LIST_NEXT(prtn, link);
+		ret = LIST_NEXT(ret, link);
 	if (ret)
 		get_prtn(ret);
```
*Listing 7. Fix.*

cursor를 전진시키면 `shutting_down` 노드를 차례로 건너뛰어 다음 live 노드나 `NULL`에 도달하므로 loop가 반드시 종료된다. advisory가 수락된 뒤 이 패치를 직접 작성해 advisory private fork에 PR로 제출했고, Jens Wiklander와 Jerome Forissier의 리뷰를 거쳐 반영되었다.

결함은 partition iteration을 도입한 `a951eb5fd0d6`("core: virt: support iterating over partitions")에서 들어왔다. `virt_next_guest()`는 4.2.0에는 존재하지 않으며, 4.3.0부터 4.11.0까지 모든 릴리스에 같은 코드가 남아 있었다.

## 7. Disclosure Timeline

| Date | Event |
|---|---|
| 2026-09-16 | Report (logic PoC, fix 포함) |
| 2026-10-05 | Security issue / severity confirmed |
| 2026-10-08 | Fix reviewed |
| 2026-12-16 | Fix and advisory published |

패치를 다듬고 리뷰해 준 OP-TEE 메인테이너 Jens Wiklander와 Jerome Forissier께 감사드린다.

## 8. Conclusion

refcount 기반 teardown은 "제거 표시가 되었지만 아직 연결된" transient state를 의도적으로 만든다. 이 상태를 처리하는 코드는 평소에 실행되지 않아 테스트로 드러나기 어렵다. 그런데 그 코드가 전역 spinlock 안에 있으면, 한 줄짜리 결함의 영향 범위가 lock을 공유하는 모든 경로, 즉 Secure World 전체로 확장된다.

## References

- [GHSA-hqjh-rj5q-8vxx](https://github.com/OP-TEE/optee_os/security/advisories/GHSA-hqjh-rj5q-8vxx)
- [OP-TEE Documentation: Virtualization](https://optee.readthedocs.io/en/latest/architecture/virtualization.html)
- [OP-TEE/optee_os](https://github.com/OP-TEE/optee_os)
- [Arm Firmware Framework for A-profile (FF-A)](https://developer.arm.com/documentation/den0077/latest)
