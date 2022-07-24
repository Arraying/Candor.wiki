Quick installation and starting guide - it's easy to get started with Candor!

## Installing & Running

Candor should be installed with [Docker](https://www.docker.com).
This guide assumes installation and basic familiarity with Docker.

### Dashboard

**Under construction.**

### Runner

```
docker container run --name runner1 \
  -e RUNNER_TOKEN=your_super_secret_token \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -p 127.0.0.1:3001:3001
  arraying/candor-runner
```

To enable archiving, see the correct environment variables in the [Configuration](#Configuration) section.

It is important to give the container access to the host machine's Docker, such that it can spin up containers.
How this is achieved depends on the installation, for more information see the [Configuration](#Configuration) section.

## Configuration

### Dashboard

**Under construction.**

### Runner

#### Docker Socket

In order to connect to the Docker socket, custom environment variables can be passed.
These are prefixed with `RUNNER_` such that they do not conflict with programs such as `docker-compose` when stored in a `.env` file.

| Name | Name in container | Default value
| --- | --- | --- |
`RUNNER_DOCKER_HOST` | `DOCKER_HOST` | |
`RUNNER_DOCKER_TLS_VERIFY` | `DOCKER_TLS_VERIFY` | |
`RUNNER_DOCKER_CERT_PATH` | `DOCKER_CERT_PATH` | |
`RUNNER_DOCKER_CLIENT_TIMEOUT` | `DOCKER_CLIENT_TIMEOUT` | |

By default, all custom configuration options are blank, which defaults to `/var/run/docker.sock`.
For more information on how the different variables work, refer to the [Docker Modem](https://github.com/apocas/docker-modem/blob/master/lib/modem.js) source code.

#### Service

| Name | Default value | Description |
| --- | --- | --- |
`RUNNER_TOKEN` | | The secret token to communicate with the dashboard; required.
`RUNNER_PORT` | `3001` | The port of the runner.
`RUNNER_LOGS` | `/var/log/candor/` | The directory in the **runner** container where logs are stored. It is recommended to create a bind mount to this to persist logs.
`RUNNER_SHARED` | | A directory on the **host** that, when provided, gets read-only mounted to `/srv/candor/` in the **stage** container. This can be used to e.g. provide SSH keys.

### S3 Archives

| Name | Default value | Description
| --- | --- | --- |
`S3_BUCKET` | | The S3 Bucket name. |
`S3_ENDPOINT` | | The endpoint.
`S3_PORT` | | The port.
`S3_ACCESS` | | The access key (username).
`S3_SECRET` | | The secret key (password).
`S3_SSL` | | Will force to use SSL if and only if set to `true`.

The region is currently hard-coded to `eu-west-1`.
For more information on these variables, refer to [MinIO](https://www.npmjs.com/package/minio).
