The current status is not much more than a design spec, and an aspiration. Nothing out there seems to be quite what we want. So we start with some design decisions.

* Lean and Customizable
    * Keep it simple as possible
    * Include containers with all-optional-modules and no-optional-modules
* Try to place responsibilities in the right/logical place
    * DockerFile has no responsibility
    * Container build scripts
    * docker-compose.yml file defines how the container participates with the whole.
* As far as possible we use official containers
    * customise building from sources (as close to the source as possible)
* AngelBox defines framework for the integration of containers
    * nothing too container specific
    * make everything a plugin/component
