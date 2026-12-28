# Can Eeros reliably stay on Apple’s Thread network?

**28 December 2026 · No verified durable join.** Use read-only inspection and
diagnostics on networks you rely on. The [Mac developer alpha](MAC-ALPHA.md)
still includes an experimental Join action. Reserve it for isolated spare equipment.

## What happened

- In an earlier standalone experiment, a Thread Pending Dataset change was
  acknowledged. The first readback disagreed. Later authenticated reads through
  all tested Eero endpoints showed the target network with no pending change.
  Days later the Eeros advertised a separate network again. A later authenticated
  check on one Eero matched the original network identity. The records do not
  establish when or why the separation occurred. This experiment predates the
  packaged Mac alpha.
- [One tester](https://www.reddit.com/r/amazoneero/comments/1xeoph6/comment/19t77sz9tfcub/)
  saw an uncertain result and never observed a successful join.
  [Another](https://www.reddit.com/r/amazoneero/comments/1xeoph6/comment/19rooabgqpr5u/)
  reported having to move Eeros back after every reboot. These reports describe
  different failures. Neither establishes a cause or how often other models fail.

**If you see an uncertain result, stop.** A lost response can follow a real change.
Use [read-only recovery checks](MAC-ALPHA-TESTER.md#if-interrupted-or-uncertain).
Do not repeat Join, reset devices or regenerate credentials. The operation affects
the whole source Thread network and has no automatic rollback.

## What “Network settings verified” means

The [Mac app](../app/lib/native/mac_move_adapter.dart#L199-L209) sets a five-minute
delay and requires at least 30 seconds of matching observations. The
[verification code](../app/lib/move/move_execution_controller.dart#L289-L337)
checks the chosen settings through the original endpoints. The Mac journal
prevents a second submission after an app restart. Neither the journal nor these
reads establish what each Eero will load at boot or whether it routes traffic.

[OpenThread](https://openthread.io/reference/group/api-operational-dataset)
distinguishes a network management request from saving a dataset locally.
The active settings may be stored and later replaced. We have no evidence
identifying a local restore, cloud sync or firmware change as the cause.
[eeroOS updates include a reboot](https://www.eero.com/support/articles/how-do-eeroos-updates-work),
so an update alone cannot distinguish those possibilities.

## Is there a supported way to do this?

We found no documented eero control for making an existing Eero installation
retain an external Apple dataset. [Eero’s keychain sync](https://www.eero.com/support/articles/what-is-thread)
shares Eero credentials with the phone. Setting up Apple devices on an Eero-created
network is a different direction of setup. [Apple’s ThreadNetwork API](https://developer.apple.com/documentation/threadnetwork/configuring-a-border-router)
can provide preferred credentials with permission. A compatible router still
needs to accept them and rejoin independently.
[Thread 1.4 credential sharing](https://www.threadgroup.org/Portals/0/Documents/Thread_1.4_Features_White_Paper_September_2024.pdf#page=6)
and [Matter’s optional PAN change feature](https://csa-iot.org/wp-content/uploads/2025/08/3-27350_matter-1-4-2-adopted-application-cluster-specification.pdf#page=718)
do not establish that capability on a particular Eero.

## What would change the recommendation?

A controlled test needs a separate Apple test network, isolated spare Eero
equipment, an empty source network and a reviewed recovery plan. Never borrow
a node from a working mesh. Coordinate the plan in [issue #10](https://github.com/Guntheruk/thread-network-tool/issues/10)
before attempting a change.

1. Record the exact hardware models, firmware, app build and baseline configuration.
   Confirm all source routers are accounted for and the target stays unchanged.
2. After one authorised move, verify the active settings and empty pending state.
   Independently confirm that each physical router participates and carries
   bidirectional test traffic. Multiple reads can reflect the same Thread leader.
3. With the joining app closed and no further writes, test ordinary reboots,
   cold power cycles, offline startup followed by internet reconnection, and an
   actual firmware update separately. Record the firmware before and after.
4. Repeat authenticated and traffic checks after each event and again after
   24–72 hours. Record any reversion as a failure. Missing evidence stays
   inconclusive. Do not automatically rejoin or retry.

[Apple’s test plan, TCBR011](https://developer.apple.com/apple-home/downloads/Thread-Test-Plan-THClient-API-R1.pdf#page=6),
also checks rejoining after a power cycle. A pass would apply only to the tested
models and firmware. Share only redacted results. Keep credentials, datasets,
addresses, device identities, network names and raw logs private.
