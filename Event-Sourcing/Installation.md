# Installation

Developer can start to use all services executing the follow command: `make dev`

If you want up all services manually then you need call the follow commands:

1. Configure exchanges and queues: `bin/console rabbitmq:configure` 
2. Up consumers: `bin/console rabbitmq:consume`
    