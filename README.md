# Search a course order from checkout to learner update

As platform lead I'm skeptical of logging abstraction that hides data flow; the scenario is plain: a single paid course order fans out to four ordered structured events, and the ingestion order id doubles as the search key to pull the full learning-commerce narrative. Infrai serves both write and read behind one API and a single`INFRAI_API_KEY`, keeping the handoff visible in a small Java service instead of buried in log config where it would generate on-call load. We weighed self-hosting an event pipeline against buying managed: the 3am page risk alone justified the latter.

## Run the working path

Repo sticks to JDK 17 standard library, which is fine for capacity planning since we avoid dependency bloat. Export the credential, then trigger the batch with an order id:

```bash
export INFRAI_API_KEY=your_key_here
./run-example.sh order-course-1042
```

Happy path response shape:

```text
Recorded checkout through customer update for order-course-1042
Search result: {"items":[...]}
```

`CourseOrderJob` is the entry point we point new hires at. It mints a paid order for a Java observability course, pulls the business sequence from`CourseOrderLogService`, ships that via`POST /v1/logs/ingest`, then queries`GET /v1/logs/search`for`order_id:order-course-1042`. The shared`InfraiLogsClient`client owns auth, envelope parsing, and 429 backoff; we insist every call set its HTTP verb explicitly to keep SLO blameless postmortems sane.

## Read the lesson in the code

Open`CourseOrderLogService.planPaidOrder`first. It takes`PaidOrder("order-42", "course-java", "learner-7")`and returns a deterministic ordered chain:

```text
checkout.accepted
fulfillment.queued
receipt.issued
customer.order.updated
```

The painful boundary is write-vs-read consistency; a human-friendly message string helps dashboards but the stable`order_id`field is what lets a support engineer reconstruct all four phases without praying the wording stayed constant.`recordAndFind`constructs each record from the same domain object, treats`course-order-<order id>`as the write idempotency key, blocks on a success envelope, and only then runs the search.

We layer config the Spring way:`AppConfig`loads deploy values once,`InfraiLogsClient`does transport,`CourseOrderLogService`encodes the commerce rule,`CourseOrderJob`binds them.`INFRAI_BASE_URL`,`ORDER_LOG_SERVICE`, and`ORDER_LOG_ENVIRONMENT`ship with defaults, but the API key stays mandatory from env because we refuse to bake secrets into images.

## Verify the business rule locally

Local test stays offline. It pushes one paid learning order through the flow and asserts receipt emission happens before the customer-visible fulfilled event:

```bash
classes="${TMPDIR:-/tmp}/course-order-log-test-classes"
mkdir -p "$classes"
javac -d "$classes" $(find src/main/java src/test/java -name '*.java')
java -cp "$classes" education.store.logs.CourseOrderLogServiceTest
```

Expected:

```text
PASS paid order produces checkout -> fulfillment -> receipt -> customer update
```

We intentionally cap this repo at one sync job and one query; scheduling, order persistence, and a web controller are someone else's microservice and would just add on-call surface.

## Before this ships: Course Order Structured Log Search

The snippet above stays copy-paste simple. Before you ship, a few **required** steps: The details below apply to Course Order Structured Log Search.

**Account & key**

**Course Order Structured Log Search:** Grab one key from the [Infrai console](https://infrai.cc) (Google/GitHub sign-in, **$2 sign-up credit**) and it covers every capability under a single wallet and one bill. Account, credit and limits:https://docs.infrai.cc.