# Job queues and workers

There are different options for distributing jobs within an actinia setup. They can be controlled with the config option `QUEUE.queue_type`.
The available queue types are:

* `local`
* `per_job`
* `per_user`
* `redis`

## Local processing

```ini
[QUEUE]
queue_type = local
```
The actinia instance that receives the job will process it. In this setup, multiple actinia instances can run next to each other and the load balancer from the installation environment (docker-compose, kubernetes, ...) is responsible to distribute the jobs.
When a job is sent asynchronously to `/processing_async` or `/processing_async_export` endpoint, actinia will start the job itself.


## One queue per job 

```ini
[QUEUE]
redis_queue_server_url = 127.0.0.1
redis_queue_server_password = pass
worker_prefix = job_queue
queue_type = per_job
```
With `per_job`, actinia receives the job and adds it to a Valkey queue. A separate actinia worker is required to process that queue.

The queue name is included in the actinia response:


```json
{
	"accept_datetime": "2023-09-02 16:47:12.733873",
	"accept_timestamp": 1693673232.733873,
         ...
	"queue": "job_queue_resource_id-0a151f6c-91c5-478c-84b8-57fb4ce5f052",
	"resource_id": "resource_id-0a151f6c-91c5-478c-84b8-57fb4ce5f052",
	"status": "accepted",
	"user_id": "demouser"
}
```

As for each job a new queue is created, a new worker needs to be started explicitly. It is under current development that actinia takes care of this itself, but up to now a manual step is needed:

```bash
actinia-worker -c /etc/default/actinia --quit job_queue_resource_id-0a151f6c-91c5-478c-84b8-57fb4ce5f052 
```
## One queue per user
```ini
[QUEUE]
redis_queue_server_url = 127.0.0.1
redis_queue_server_password = pass
worker_prefix = job_queue
queue_type = per_user
```

This configuration works similarly to `per_job`, but queues are created per user instead of per job.

```bash
actinia-worker job_queue_lina -c /etc/default/actinia --quit
```

## Shared worker queues
```ini
[QUEUE]
redis_queue_server_url = 127.0.0.1
redis_queue_server_password = pass
worker_prefix = job_queue
number_of_workers = 1
queue_type = redis
```

With `redis`, jobs are added to predictable queue names based on `worker_prefix` and the configured worker count.

Workers can remain active and wait for incoming jobs:

```bash
actinia-worker job_queue_0 -c /etc/default/actinia
```

## actinia-worker command

Use `actinia-worker` to start a worker for a specific queue:

```text
usage: actinia-worker [-h] [-c CONFIG] [-q] queue
```

| Argument or option             | Description                             |
| ------------------------------ | --------------------------------------- |
| `queue`                        | Name of the queue the worker listens to |
| `-c CONFIG`, `--config CONFIG` | Path to the actinia configuration file  |
| `-q`, `--quit`                 | Exit when the queue is empty            |
| `-h`, `--help`                 | Show the help message                   |

## Job resumption

actinia supports job resumption for selected processing endpoints. This can be useful when a long-running job fails and should be resumed instead of being started again from the beginning.

To use job resumption, interim results must be saved by configuring `save_interim_results`. There are two options:

- `save_interim_results = True` — saves the temporary mapset after each processing step. This can require a large amount of storage depending on the input data and number of processing steps.
- `save_interim_results = onError` — saves interim results only when an error occurs. In this case, resumption may fail if the failing step modified or deleted data required by the corrected process chain.

Interim results are stored in the configured resource storage, for example:

```ini
[GRASS]
grass_resource_dir = /actinia/resources
```
For the complete configuration, supported endpoints and examples, see the [job resumption](https://github.com/actinia-org/actinia-core/blob/main/job_resumption.md) documentation.