# Redis Queue for Jobs

There are different options for distributing jobs within an actinia setup. They can be controlled with the config option `QUEUE.queue_type`.
The options are:

## local
```
[QUEUE]
queue_type = local
```
The actinia instance which receives the job will process it. In this setup, multiple actinia instances can run next to each other and the load balancer from the installation environment (docker-compose, kubernetes, ...) is responsible to distribute the jobs.
When a job is send asynronously to `/processing_async` or `/processing_async_export` endpoint, actinia will start the job itself.


## per_job
```
[QUEUE]
redis_queue_server_url = 127.0.0.1
redis_queue_server_password = pass
worker_prefix = job_queue
queue_type = per_job
```
In this case, actinia will receive the job and write it into the redis queue. An actinia worker is needed to process the job. The worker needs to listen to the queue. The name can be found in the actinia response at "queue":
```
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

```
actinia-worker -c /etc/default/actinia --quit job_queue_resource_id-0a151f6c-91c5-478c-84b8-57fb4ce5f052 
```
