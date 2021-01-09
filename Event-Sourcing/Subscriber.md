# Subscriber

Subscribers are subscribed to [domain events](https://github.com/pgrau/quotes/wiki/Domain-Events)

The most common case is build materialized views with projections.

[Example](https://github.com/pgrau/quotes/blob/main/src/Api/Domain/Event/Author/CreateAuthorSubscriber.php):

```
class CreateAuthorSubscriber implements DomainEventSubscriber
{
    public function __construct(private AuthorProjection $authorProjection)
    {
    }

    public static function subscribedTo(): array
    {
        return [AuthorCreatedV1::class];
    }

    public function handle(DomainEvent $domainEvent): void
    {
        $this->authorProjection->projectAuthorCreated($domainEvent);
    }
}
```

Subscribers can be executed sync or async mode.

1. Syncronous Subscribers

   You can subscribe subscribers in the [event bus](https://github.com/pgrau/quotes/blob/main/src/Shared/Infrastructure/Bus/Custom/CustomEventBus.php).

   ```
   public function subscribe(DomainEventSubscriber ...$subscribers): void
   ``` 

1. Asyncronous Subscribers

   They are configured on the [mapper subscriber](https://github.com/pgrau/quotes/blob/main/src/Shared/Infrastructure/MessageBroker/SubscriberMapper.php).

   ```
   /**
     * Key => name of domain event
     * Value => array of id's of service container
     */
    protected function map(): array
    {
        return [
            AuthorCreatedV1::EVENT_NAME => ['quote.api.subscriber.create.author'],
            QuoteCreatedV1::EVENT_NAME => ['quote.api.subscriber.create.quote'],
            ShoutsByAuthorRequestedV1::EVENT_NAME => ['quote.api.subscriber.get.shouts.by.author'],
        ];
    }
   ```

    





