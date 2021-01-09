# Domain Events

Domain events are part of [Event-Sourcing-Architecture](Event-Sourcing-Architecture.md

We have tow kind of domain events:

1. **Domain events**

    1.1 Events are immutable and can be stored using an append-only operation.

    1.2 Events are simple objects that describe some action that occurred.

    1.3 Events typically have meaning for a domain expert.

2. **Stored events** 

    1.1 Events have been stored using an append-only operation


Properties of domain events:

1. **ID** Is the identifier of the domain event and it's an [UUID](https://en.wikipedia.org/wiki/Universally_unique_identifier)
2. **AGGREGATE ID** Is the identifier of the [aggregate]
3. **VERSION** Is a version generated of the domain events. This is useful when order of domain events is important.
4. **NAME** Is the type of the domain event.
5. **PAYLOAD** contain all attributes of the domain event and it will be stored as json.
6. **PRIORITY** of the domain event. Subscribers will receive the domain events by priority.
7. **IS PUBLISHABLE** indicates if the domain event mus be published on the [message broker](https://github.com/pgrau/quotes/wiki/Message-Broker).
8. **OCCURRED ON** indicates the time has been created the domain event. All dates stored include milliseconds.

[Example of domain event](https://github.com/pgrau/quotes/blob/main/src/Api/Domain/Model/Author/AuthorCreatedV1.php):

https://github.com/pgrau/quotes/blob/main/src/Api/Domain/Model/Author/AuthorCreatedV1.php

[Example of stored event](https://github.com/pgrau/quotes/blob/main/src/Shared/Domain/Model/Event/StoredEvent.php):

https://github.com/pgrau/quotes/blob/main/src/Shared/Domain/Model/Event/StoredEvent.php


