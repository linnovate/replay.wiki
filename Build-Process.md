# Build Process Problems and solutions

At this stage, the addresses of the host and api have to be specified in the environment variables upon building with webpack.

We need to create a script that will deal with this upon building the docker for the nginx.

At this stage, the api and ui are the on the same domain.
A potential solution would be that if no environment variable is set, that the webpack build will set api to be the localdomain/api