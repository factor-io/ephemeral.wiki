The ultimate goal of Ephemeral is to create a API Service (and a ruby client + CLI) which acts as a single point to a farm of Docker hosts to execute short-lived work (like builds and test runs). At scale it requires that the Docker hosts be distributed (and scaled horizontally), while the API remains as the single point of entry (though it too can be horizontally scaled).

Unlike a traditional "PaaS", this differs in a few ways:
- The workloads run for a fixed amount of time (not indefinitely).
- The workloads can be timeboxed (e.g. 10 minutes to complete work).
- The services which are running the work do not need ingress networking.

## Iteration 0.A: Development environment
Iteration 0.A is about setting up the development framework and environment including CI, CD, tests, badges, and Hello World functionality. The APIs will not implement the proper classes, methods, or logic; this is only about the development environment.
- [x] API Service based on [Grape](https://github.com/intridea/grape)
  - [x] Tests implemented with RSpec
  - [x] Continuous Integration with Travis
  - [x] Continuous Deployment to Heroku
  - [x] Badges for Code Climate, Test Coverage, Build Status
  - [x] Implements basic Hello World functionality
- [x] [Ephemeral Client](https://github.com/factor-io/ephemeral-client) library and CLI gem.
  - [x] Tests implemented with RSpec
  - [x] Continuous Integration with Travis
  - [x] Continuous Deployment to Ruby Gems
  - [x] Badges for Code Climate, Test Coverage, Build Status, Gem version, Docs
  - [x] Implements basic Hello World functionality
- [x] Worker process based on [Sidekiq](https://github.com/mperham/sidekiq)
  - [x] Tests implemented with RSPec
  - [x] Continuous Integration with Travis
  - [x] Continuous Deployment to Heroku
  - [x] Able to receive work requests from Redis (using IRB to push work)

## Iteration 0.B: Stubbed application
While Iteration 0.A was about the development environment, Iterations 0.A is about stubbing out the application. This means all the classes and method definitions will be created, but the logic inside of them will not be defined. The tests will be placeholder tests designed to pass.
- [x] Stub the API resources/endpoints for the API Service and Worker.
- [x] Stub an Adapter Model to integrate with Docker providers (e.g. Tutum).
- [x] Stub Tutum as an Adapter.
- [x] Ephemeral Client fully wraps all the calls to the API Service. This client should be done.

## Iteration 1: E2E Demo
This can be considered the first public release. At this point, we can create an end-to-end demo of the service; but not all runtimes, commands, or services are supported.
- [x] Demonstrate running `eph build https://github.com/skierkowski/hello/archive/master.zip middleman` from the command-line.
  - [x] Runs the command `bundle exec rake` on the repo.
  - [x] It will display the job number (e.g. 543234)
- [x] Demonstrate running `eph logs 543234`
  - [x] Returns the output of the previous command
- [ ] Implement core functionality in the API Service and Worker
  - [ ] All critical-path APIs are fully functional
  - [x] The build runtime [buildpack-deps](https://registry.hub.docker.com/_/buildpack-deps/) is implemented to run the [Ruby build runtime](https://github.com/docker-library/docs/tree/master/ruby)
  - [x] Adapter for Tutum is implement
  - [ ] Worker uses ephemeral-client for all updates to API; Client lib implements all operations on API

## Iteration 2: Production-ready
- [ ] Add authentication and registration to the API Service and CLI tool
- [ ] Implement an endpoint to GET files after a build is complete
- [ ] Implement the full list of supported runtimes from docker-library
- [ ] Add proper error handling
- [ ] Client Lib is fully documented
- [ ] http://ephemeral.io/ site has getting started guide

## Iteration 3: Scaling
- [ ] Add more service provider adapters
- [ ] Enable running multiple instances of the worker
- [ ] Enable running multiple instances of the API Service

## Iteration 4: New Features
- [ ] Add a WebSocket endpoint to the API Service to 'pull' logs from the host