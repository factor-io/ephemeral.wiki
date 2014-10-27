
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