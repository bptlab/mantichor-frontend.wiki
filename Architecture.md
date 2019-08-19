![Architecture Image](https://user-images.githubusercontent.com/17351844/63260329-f1369780-c280-11e9-8015-0b69282a4219.png)

Mantichor is structured into three main components: frontend, blockchain adapter(s) and share server.
All of these components are developed independently and therefore have their own repositories.

The [Mantichor frontend](https://github.com/bptlab/mantichor-frontend) is the visual component of the project. It connects both the share server and the blockchain adapter through REST APIs and provides a user interface for modelling and executing choreographies.

Mantichor blockchain adapter(s) are the connections to the blockchain. They provide a unified REST API to deploy and execute choreography models. Currently, there are two different blockchain adapters implementing this API:
* [Adapter for Tezos](https://github.com/bptlab/mantichor-tezos)
* [Adapter for Corda](https://github.com/bptlab/mantichor-corda)

The [Mantichor share server](https://github.com/bptlab/mantichor-share) is responsible for exchanging choreography models and execution instances between participants. It provides a rest API to push models to the server and distribute them to other clients.