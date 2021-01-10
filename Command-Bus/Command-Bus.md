# 🎯 Command Bus

We use the command bus for all use cases need be executed with transaction

We use the follow open source packages:

- https://tactician.thephpleague.com/plugins/container/
- https://tactician.thephpleague.com/plugins/doctrine/

If you want add a new command you need do the follow steps:

- Add your command handler on [CommandBusFactory::map](https://github.com/pgrau/quotes/blob/main/src/Shared/Infrastructure/Bus/League/CommandBusFactory.php)
- Configure your command handler on [CommandBusProvider](https://github.com/pgrau/quotes/blob/main/src/Shared/Infrastructure/Bus/League/CommandBusProvider.php)

Example of use:


[CLI](https://github.com/pgrau/quotes/blob/main/src/Api/Infrastructure/UI/Command/Author/ImportAuthorsCommand.php):

```
     ...
     
     $command = new ImportAuthorsCommand($data);

     $this->commandBus->dispatch($command);

     ...
```

[Command Handler](https://github.com/pgrau/quotes/blob/main/src/Api/Application/Command/ImportAuthors/ImportAuthorsCommandHandler.php)

```
    ...
    public function __invoke(ImportAuthorsCommand $command): void
    {
        $collection = [];
        foreach ($command->data() as $item) {
            Assert::keyExists($item, 'author');
            $author = Author::create($item['author']);

            if (isset($collection[$author->id()])) {
                continue;
            }

            $collection[$author->id()] = $author->id();

            $this->eventBus->publish(...$author->pullDomainEvents());
        }
    }
    ...
```