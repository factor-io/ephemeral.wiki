The ultimate goal of Ephemeral is to create a API Service (and a ruby client + CLI) which acts as a single point to a farm of Docker hosts to execute short-lived work (like builds and test runs). At scale it requires that the Docker hosts be distributed (and scaled horizontally), while the API remains as the single point of entry (though it too can be horizontally scaled).

Unlike a traditional "PaaS", this differs in a few ways:
- The workloads run for a fixed amount of time (not indefinitely).
- The workloads can be timeboxed to a specific time (e.g. 10 minutes to complete work).
- The services which are running the work do not need to be reachable from the outside network.

# Roadmap

## Iteration 1:
- [Grape](https://github.com/intridea/grape) API service
- Create `ephemeral` gem to act as API Client and CLI tool to the service
- Service only has the ability to create, start, stop, and terminate Docker containers
- A few conditions to simplify the implementation...
  - Docker host is on the same machine as the API Service
  - Communication between the API Service and Docker can be synchronous (for now).

## Iteration 2:
- Make communication between API Service and Docker async

## Iteration 3
- Move Docker to a different server
- Likely need a new type of host on the same server as

## Iteration 4:
- Enable multiple Docker hosts per single API Service

## Iteration 5:
- Add a WebSocket endpoint to the API Service to 'pull' logs from the host