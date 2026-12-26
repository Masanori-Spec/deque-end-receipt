# DequeEndReceipt

[配布ZIPをダウンロード](./DequeEndReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


Offline review of Java 21 Deque endpoint, stack/queue alias and nullable-backend migrations. ArrayDeque rejects null elements; LinkedList permits them. A poll/peek returning null can mean an empty deque or an actual null element. Reverse-ordered views swap heads/tails without creating a separate deque. A bulk insertion that throws may already have changed its backing deque. Review actual endpoint behavior, exact backing/reverse contents and results, and find the minimum permitted policy change.

**Synthetic small nullable integers only**, fixed ArrayDeque and LinkedList, single thread, unbounded application capacity (no simulated bounded queue). No real records, arbitrary objects/code/collections/equality callbacks, external mutation, file/network access or dependencies other than installed Java/Python.

## Run

Python 3 standard library plus OpenJDK **21.0.13.1** source-file launcher/compiler (verified Python 3.12.16/Linux). Unsupported version, launch failure/timeout, or native/model difference HOLD. Unzip to fresh paths:

    python3 -B deque_end.py plan examples/01-backend-null-insert.json --out receipt.json --export replay
    python3 -B deque_end.py check examples/01-backend-null-insert.json receipt.json
    python3 -B replay/replay.py replay/recipe.json --out-dir rerun

Plan/replay exit 0 certified, 3 HOLD, 2 invalid input/I/O. Check recomputes whole receipt including correct HOLD. No overwrite. Successful export includes recipe, trace, observations, standalone replay.py and DequeProbe.java, .final (compact normalized ASCII JSON backing ordered list, no added newline), .evidence.json. Standalone replay launches a new JVM. Use validated Python wrapper.

## Differences

- First operation selects constructor backend. Actual new ArrayDeque(Collection) throws NullPointerException for a supplied null element. new LinkedList(Collection) accepts null. Constructor failure has no available receiver; later sites are unavailable. An old/reference constructor failure HOLDs the contract. A candidate constructor failure is ineligible; allowed edits may instead select LinkedList.
- ArrayDeque rejects null addFirst/addLast/push/offer/add and bulk insertion. LinkedList permits null element. Query/removal of object null on ArrayDeque is false in this scope. Null in a LinkedList is legitimate; read/removal of null has return_kind value, not a missing result. Compare element_found from observed pre-state, contents and removed_count to distinguish a successful null element from empty null sentinel.
- At empty deque, poll/peek (head or tail) return null; remove/get/element/pop throw NoSuchElementException. The aliases follow Java Queue/Deque/stack semantics: add/offer add to tail, push adds to head, remove/poll/element/peek access head, pop removes head. void addFirst/addLast/push vs boolean add/offer differ in result kind even with equal state. No capacity failure is induced.
- Actual reverse-ordered view is obtained once and retained through each native profile; operations are dispatched on backing or its live reverse. Reverse first is backing last, and reverse last is backing first. First/last occurrence deletion follows selected view order. removeValue invokes remove(Object), not LinkedList remove(int). Native iteration of both views after each operation verifies order/propagation; reverse_back_same measures actual view.reversed()==backing for these versions/classes, not universal reference identity.
- addAll receives a fresh ordinary ArrayList of up to four supplied elements, appended to selected view's tail in iterator order (underlying prefix in reversed order for reverse). Actual JDK ArrayDeque forward and reverse addAll may insert preceding nonnull values then throw at null; changes are retained and measured. LinkedList accepts all allowed elements. This is a measured implementation behavior, not a general atomic-bulk guarantee. No adding a collection to itself.
- The harness catches expected runtime exceptions then continues on the same live deque, except constructor failure. It is not a promise that an uncaught production exception continues.

## Contract v1

- 1..48 sites, each old and 1..5 distinct choices, choice0 candidate. Every profile's site1 **must** be init with backend array/linked; no other site may be init. Fixtures 1..6, each values array of 0..8 integers [-20,20] or null; probes <=16 unique nonempty lowercase hex patterns 1..8 bytes. Up to 196 elements with maximum allowed bulk additions.
- Every later operation has op, route forward/reverse, and only required arguments. Supported:

| op family | extra |
|---|---|
| addFirst, addLast, push, add, offer, offerFirst, offerLast | value (nullable small int) |
| removeFirstOccurrence, removeLastOccurrence, removeValue, contains | value (nullable small int) |
| addAll | values (0..4 nullable small ints) |
| removeFirst, removeLast, remove, pop, pollFirst, pollLast, poll | none |
| getFirst, getLast, element, peekFirst, peekLast, peek | none |
| clear, size, isEmpty | none |

No ListIterator, indexed operations, custom comparator/equality, concurrent/fail-fast behavior, capacity-restricted deque, arbitrary bulk subclass, other backends, external deque/alias, system data or persistence.

- Stage0 fixture_initial values only: fixture_values carries input throughout. Values and backend unavailable before construction. Site1 init status ok or init_exception; unavailable sites afterward if construction fails. Expected later API exceptions status exception and continue, unlike native_mismatch/unsupported_runtime/blocked. Current backend and route (null for init/initial), actual values from backing iterator, reverse_values from retained reverse view iterator, length/reverse_length and empty/reverse_empty from actual size/isEmpty, front/back from peekFirst/peekLast, reverse_back_same native identity check.
- return_kind value/bool/int/none and returned nullable integer, boolean or null; int for size, none for void/no return or exception. exception actual Java class only, error_count cumulative; no messages/stack. element_found inferred from actual pre-call nonempty state for head/tail reads/removals including throwing empty calls (null otherwise), not a separate JVM API. added_count/removed_count are net increase/decrease in observed number of elements; changed checks ordered backing list difference; init/unavailable have no comparable pre/post state so false/0. Partial bulk failure may have added_count >0. Null return alone does not establish presence or removal.
- output_hex and .final encode only normalized backing list (JSON null when unavailable, but no certified export of failed initialization). size byte count, count/counts nonoverlapping literal probe bytes (not semantic integer occurrence). diagnostic normalized successful native-profile comparison marker, not process exit or stderr.
- Views 1..60: id/fixture/stage/metric/target (old/candidate exact hard equality, soft secondary objective), >=1 hard. Metrics state/status/output_hex/size/counts/count/fixture_values/backend/route/values/reverse_values/length/reverse_length/empty/reverse_empty/front/back/reverse_back_same/return_kind/returned/exception/error_count/element_found/added_count/removed_count/changed/diagnostic. count requires declared probe. To preserve returned value kind, actual error, backend or view order, select those observations; equal backing lists alone do not prove equivalent future behavior.
- Objective fewest changed sites vs candidate, then changed views including soft, then lexicographic indices. Full first feasible depth required; encountered native/model mismatch there or in references HOLD. Cap <=10,000 candidate vectors, incomplete proof HOLD. JSON <=6 MB. Certification only for supported input/operations/classes and explicitly protected observations, not guaranteed absence of exceptions or safety of production migration.

## Verify

    python3 -B tests/oracle.py
    python3 -B tests/matrix.py
    python3 -B tests/release.py
    sha256sum -c SHA256SUMS

[Java SE21 Deque](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Deque.html), [ArrayDeque](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/ArrayDeque.html), [LinkedList](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/LinkedList.html), [Queue](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Queue.html). Java supplies the actual methods; this tool adds backend migration/endpoint/reversed-view evidence, independent orientation tuple relation and exact minimum policy search. IteratorCursorReceipt examines ListIterator cursor/last target, AccessOrderReceipt ordered maps/cache eviction, HeapBoundaryReceipt heaps. See VALIDATION.md and verification JSON. MIT and inherited notices; Java external, not bundled.
