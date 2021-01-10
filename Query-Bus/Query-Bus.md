# 🎯 Command Bus

We use the command bus for all use cases need be executed without transaction

We use the follow open source packages:

- https://tactician.thephpleague.com/plugins/container/

If you want add a new query you need do the follow steps:

- Add your query handler on [QueryBusFactory::map](https://github.com/pgrau/quotes/blob/main/src/Shared/Infrastructure/Bus/League/QueryBusFactory.php)
- Comfigure your command handler on [QueryBusProvider](https://github.com/pgrau/quotes/blob/main/src/Shared/Infrastructure/Bus/League/QueryBusProvider.php)

Example of use:

[Controller](https://github.com/pgrau/quotes/blob/main/src/Api/Infrastructure/UI/Controller/GetShoutsByAuthor/GetShoutsByAuthorController.php):

```
     ...
     
     $query = new GetShoutsByAuthorQuery($authorId, (int) $limit);

     $response = $this->queryBus->ask($query)

     ...
```

[Query Handler](https://github.com/pgrau/quotes/blob/main/src/Api/Application/Query/GetShoutsByAuthor/GetShoutsByAuthorQueryHandler.php)

```
    ...
    public function __invoke(GetShoutsByAuthorQuery $query): GetShoutsByAuthorQueryResponse
    {
        if ($query->limit() <= 0 || $query->limit() > 10) {
            $msg = \sprintf('Limit must be between 1 and 10. Got(%d)', $query->limit());
            throw new BadRequestException($msg);
        }

        $keyCache = ShoutsByAuthorRequestedV1::EVENT_NAME.$query->authorId().$query->limit();

        if (! $shouts = $this->cacheRepository->get($keyCache)) {

            $author = $this->authorRepository->getOne($query->authorId());
            $shouts = $this->quoteRepository->findByAuthor($author->id(), $query->limit());
            $shouts = ShoutCollection::fromQuotes(...$shouts);

            $this->domainEventPublisher->publish(
                new ShoutsByAuthorRequestedV1($this->serializer->serialize($shouts), $author->id(), $query->limit())
            );
        }

        $response = new GetShoutsByAuthorQueryResponse($shouts);

        return $response;
    }
    ...
```
