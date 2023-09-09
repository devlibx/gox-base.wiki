# MySQL Backed Queue Interface

The MySQL Backed Queue Interface is a versatile and efficient solution for managing queues in your applications. This interface allows you to schedule, poll, fetch job details, and manage job statuses in a queue system backed by a MySQL database.

## Table of Contents

- [Introduction](#introduction)
- [Features](#features)
- [Getting Started](#getting-started)
- [Methods](#methods)
- [Usage Examples](#usage-examples)
- [Contributing](#contributing)
- [License](#license)

## Introduction

Queues are a fundamental component in many applications, enabling asynchronous processing of tasks and managing workloads efficiently. The MySQL Backed Queue Interface is designed to simplify the implementation of queue systems within your Go applications, leveraging the power and reliability of MySQL as the storage backend.

## Features

- **Schedule Jobs:** Schedule jobs to be executed at a specified time in the future.
- **Polling:** Retrieve and execute jobs immediately from the queue.
- **Job Details:** Fetch detailed information about a specific job in the queue.
- **Retry Mechanism:** Mark jobs as failed and schedule them for automatic retry.
- **Job Completion:** Mark jobs as completed when they have been successfully processed.

## Getting Started

To start using the MySQL Backed Queue Interface in your Go application, follow these steps:

1. **Installation**:
   - Make sure you have Go installed on your system.
   - Install the MySQL Backed Queue Interface package:

     ```shell
     go get github.com/devlibx/gox-base
     ```

2. **Database Setup**:
   - Configure your MySQL database and connection settings.

```sql

CREATE TABLE `jobs`
(
   `id`                varchar(40)      NOT NULL,
   `tenant`            TINYINT UNSIGNED NOT NULL DEFAULT '0',
   `correlation_id`    varchar(128)              DEFAULT NULL,
   `job_type`          TINYINT UNSIGNED NOT NULL DEFAULT '1',
   `state`             TINYINT UNSIGNED NOT NULL DEFAULT '1',
   `sub_state`         TINYINT UNSIGNED NOT NULL DEFAULT '11',
   `pending_execution` TINYINT UNSIGNED NOT NULL DEFAULT '3',
   `version`           TINYINT UNSIGNED NOT NULL DEFAULT '0',
   `process_at`        timestamp        NOT NULL,
   `part`              timestamp        NOT NULL,
   `created_at`        timestamp        NOT NULL DEFAULT CURRENT_TIMESTAMP,
   `updated_at`        timestamp        NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
   PRIMARY KEY (`id`, `part`),
   KEY `process_at_index` (`process_at`, `job_type`, `state`, `tenant`, `pending_execution`),
   KEY `job_type_index` (`job_type`, `state`, `tenant`)
) PARTITION BY RANGE (UNIX_TIMESTAMP(`part`)) (
   PARTITION p202309_week1 VALUES LESS THAN (UNIX_TIMESTAMP('2023-09-04')), -- Week 1 (Sep 2023)
   PARTITION p202309_week2 VALUES LESS THAN (UNIX_TIMESTAMP('2023-09-11')), -- Week 2 (Sep 2023)
   PARTITION p202309_week3 VALUES LESS THAN (UNIX_TIMESTAMP('2023-09-18')), -- Week 3 (Sep 2023)
   PARTITION p202309_week4 VALUES LESS THAN (UNIX_TIMESTAMP('2023-09-25')), -- Week 4 (Sep 2023)
   PARTITION p202310_week1 VALUES LESS THAN (UNIX_TIMESTAMP('2023-10-02')),
   PARTITION p202310_week2 VALUES LESS THAN (UNIX_TIMESTAMP('2023-10-12')),
   PARTITION p202310_week3 VALUES LESS THAN (UNIX_TIMESTAMP('2023-10-20'))
   );

CREATE TABLE `jobs_data`
(
   `id`           varchar(40)      NOT NULL,
   `tenant`       TINYINT UNSIGNED NOT NULL DEFAULT '0',
   `properties`   text                      DEFAULT NULL,
   `string_udf_1` text,
   `string_udf_2` text,
   `int_udf_1`    int                       DEFAULT NULL,
   `int_udf_2`    int                       DEFAULT NULL,
   `part`         timestamp        NOT NULL,
   `retry_group`  varchar(40)      NOT NULL,
   `created_at`   timestamp        NULL     DEFAULT CURRENT_TIMESTAMP,
   `updated_at`   timestamp        NULL     DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
   PRIMARY KEY (`id`, `part`)
) PARTITION BY RANGE (UNIX_TIMESTAMP(`part`)) (
   PARTITION p202309_week1 VALUES LESS THAN (UNIX_TIMESTAMP('2023-09-04')), -- Week 1 (Sep 2023)
   PARTITION p202309_week2 VALUES LESS THAN (UNIX_TIMESTAMP('2023-09-11')), -- Week 2 (Sep 2023)
   PARTITION p202309_week3 VALUES LESS THAN (UNIX_TIMESTAMP('2023-09-18')), -- Week 3 (Sep 2023)
   PARTITION p202309_week4 VALUES LESS THAN (UNIX_TIMESTAMP('2023-09-25')), -- Week 4 (Sep 2023)
   PARTITION p202310_week1 VALUES LESS THAN (UNIX_TIMESTAMP('2023-10-02')),
   PARTITION p202310_week2 VALUES LESS THAN (UNIX_TIMESTAMP('2023-10-12')),
   PARTITION p202310_week3 VALUES LESS THAN (UNIX_TIMESTAMP('2023-10-20'))
   );
```

3. **Integration**:
   - Import the package into your Go code:

     ```go
     import "github.com/devlibx/gox-base/queue"
     ```

   - Implement the `Queue` interface methods in your application according to your specific use case.

4. **Usage**:
   - Utilize the provided methods to manage your queue efficiently.

## Methods

The `Queue` interface provides the following methods for queue management:

- `Schedule(ctx context.Context, req ScheduleRequest) (*ScheduleResponse, error)`: Schedule a job for future execution.
  - Allows user to set 4 udf (string_udf_1, string_udf_2, int_udf_1, int_udf_2) for the job
  - If needed user can create index on these to lookup
  - Allows user to set job data in `properties`
  - Each job is scheduled with a column `retry_group`, which can be used to get all retried jobs

- `Poll(ctx context.Context, req PollRequest) (*PollResponse, error)`: Retrieve and execute a job immediately.
- `FetchJobDetails(ctx context.Context, req JobDetailsRequest) (*JobDetailsResponse, error)`: Get detailed information about a specific job.
- `MarkJobFailedAndScheduleRetry(ctx context.Context, req MarkJobFailedWithRetryRequest) (*MarkJobFailedWithRetryResponse, error)`: Mark a job as failed and schedule it for retry.
- `MarkJobCompleted(ctx context.Context, req MarkJobCompletedRequest) (*MarkJobCompletedResponse, error)`: Mark a job as completed.

## Usage Examples

Here are some examples of how to use the MySQL Backed Queue Interface in your Go application:

``` shell
A full working code is in this sample file => queue/example/perf/perf.go
```

```go
var globalTenant = 1
var globalJobType = 2

// Setup a store backend - same store backend can be used in one or more queues
storeBackend, err := mysqlQueue.NewMySqlBackedStore(queue.MySqlBackedStoreBackendConfig{
		Host:              os.Getenv("DB_URL"),
		User:              os.Getenv("DB_USER"),
		Password:          os.Getenv("DB_PASS"),
		Database:          os.Getenv("DB_NAME"),
		Port:              3306,
		MaxOpenConnection: 100,
		MaxIdleConnection: 100,
		ConnMaxLifetime:   60,
		Properties:        gox.StringObjectMap{},
	}, true)

// Create a queue 
appQueue, err := mysqlQueue.NewQueue(
		crossFunction,
		storeBackend,
		queue.MySqlBackedQueueConfig{
			Tenant:                     globalTenant,
			UsePreparedStatement:       true,
			UseMinQueryToPickLatestRow: true,
		},
		nil,
		queue.NewUdfAndTableNameQueryRewriter("jobs"),
	)

// Schedule a job for tenant=globalTenant and with jobType=globalJobType
// "At" is when you want to schedule the job - in this example we schedule job for now
// "RemainingExecution" - how many time it will be retry if failed (total = 1 + RemainingExecution execution will happen in case of error)
ctx, cancelContext := context.WithTimeout(context.Background(), 1*time.Second)
		if rs, err := appQueue.Schedule(ctx, queue.ScheduleRequest{
			Tenant:             globalTenant,
			JobType:            globalJobType,
			At:                 now,
			RemainingExecution: 3,
			Properties:         map[string]interface{}{"info": fmt.Sprintf("%d", counter)},
		}); 

// Poll for job which can be executed
ctx, cancelContext := context.WithTimeout(context.Background(), 1*time.Second)
if rs, err := appQueue.Poll(ctx, 
                            queue.PollRequest{
                                Tenant:  globalTenant,
             			JobType: globalJobType,
		             }
                           ); 
// VIMP - if we don't have jobs to run now we will get error. So you should wait before polling again
if err != nil {
     var e *queue.PollResponseError
     if errors.As(err, &e) {	
        time.Sleep(e.WaitForDurationBeforeTrying)
	continue
     } else {
       // Some unknown error
     }
}


// Fetch details of job 
fetchJobResponse, fetchJobErr := appQueue.FetchJobDetails(context.Background(), queue.JobDetailsRequest{Id: rs.Id})

// If you are Ok then mark the job completed
_, err := appQueue.MarkJobCompleted(context.Background(), queue.MarkJobCompletedRequest{Id: rs.Id})

// If something goes wrong mark it failed and also schedule for retry
resp, err := appQueue.MarkJobFailedAndScheduleRetry(
       context.Background(), 
       queue.MarkJobFailedWithRetryRequest{
           Id: rs.Id,
           ScheduleRetryAt: fetchJobResponse.At.Add(time.Hour),
      },
);
if err != nil {
  if rest.Done {
     // Job is marked failed and new job is scheduled for retry
     // resp.RetryJobId is the job id of new job
  } else {
     // No new retry allowed - all retry done
  }
}
```

## Performance
Given below are some perfromance numbers for the perf tests done (code = queue/example/perf/perf.go).
1. We schedule jobs as fast as possible. 50% jobs are schedule for now so that they can be picked asap. 
2. 25% are scheduled for next N hrs to so that we can simulate lot of jobs in the database
3. 25% are scheduled for next -N hrs to so that we can simulate lot of jobs in the database
4. We also schedule 20-30% jobs for 2 more tenants and 2 more job types to make sure we are able to work with more tenants

HW:
1. db.r5.large DB
2. One m5.large to run the client application to generate this load
3. Cost = ~7-8$ Per day (with ~300-400GB data). Given below are the no of jobs in this DB.
```
SELECT TABLE_NAME, PARTITION_NAME, TABLE_ROWS FROM information_schema.PARTITIONS WHERE TABLE_NAME = 'jobs';
+------------+----------------+------------+
| TABLE_NAME | PARTITION_NAME | TABLE_ROWS |
+------------+----------------+------------+
| jobs       | p202309_week1  |   45399399 |
| jobs       | p202309_week2  |  788255657 |
| jobs       | p202309_week3  |   12121235 |
| jobs       | p202309_week4  |   11780876 |
| jobs       | p202310_week1  |   12441774 |
| jobs       | p202310_week2  |    7147026 |
+------------+----------------+------------+
```

Some perf logs showing 9.5M jobs scheduled. 
* ~0.9M jobs read for <tenant, job type = 1, 2>.
* 48K time we did not have jobs to process currently.
* Each log line is printed after 100 successful poll for current time jobs (100-200 RPS jobs are proceeding)
  - This includes posting jobs from 50 thread, reading jobs from 50 threads. Marking 20-30% jobs as failed and setting retries.
```
metrics: 09:44:20.421771 counter write
metrics: 09:44:20.421789   count:         9456017
metrics: 09:44:20.421795 counter read
metrics: 09:44:20.421803   count:          905276
metrics: 09:44:20.421805 counter read_error
metrics: 09:44:20.421811   count:               0
metrics: 09:44:20.421817 counter read_no_record
metrics: 09:44:20.421823   count:               0
metrics: 09:44:20.421827 counter mark_job_completed_error
metrics: 09:44:20.421829   count:               0
metrics: 09:44:20.421832 counter mark_job_failed_error
metrics: 09:44:20.421836   count:               0
metrics: 09:44:20.421842 counter write_error
metrics: 09:44:20.421848   count:               0
metrics: 09:44:20.421854 counter read_wait
metrics: 09:44:20.421859   count:           48652
metrics: 09:44:20.421865 counter fetch_job_error
metrics: 09:44:20.421868   count:               0
Result = PollResponse{Id:01H9FS8A9048END2QMPS6ZYC46, ProcessAtTimeUsed:2023-09-04T09:44:20Z, RecordPartitionTime:2023-09-04T09:44:20Z}  count = 905302  time = 383 Total = 4200168 FetchJobError = <nil> UpdateError = <nil>
Result = PollResponse{Id:01H9FS8A90G0VGABFHERYVV9BK, ProcessAtTimeUsed:2023-09-04T09:44:20Z, RecordPartitionTime:2023-09-04T09:44:20Z}  count = 905439  time = 484 Total = 4200652 FetchJobError = <nil> UpdateError = <nil>
Result = PollResponse{Id:01H9FS8B88ZHH90J5J1VCPDR14, ProcessAtTimeUsed:2023-09-04T09:44:21Z, RecordPartitionTime:2023-09-04T09:44:21Z}  count = 905502  time = 230 Total = 4200883 FetchJobError = <nil> UpdateError = <nil>
Result = PollResponse{Id:01H9FS8B8808KY0977Q6D3TWB4, ProcessAtTimeUsed:2023-09-04T09:44:21Z, RecordPartitionTime:2023-09-04T09:44:21Z}  count = 905627  time = 830 Total = 4201713 FetchJobError = <nil> UpdateError = <nil>
Result = PollResponse{Id:01H9FS8C7GB4BP0RVBSP0E5GKH, ProcessAtTimeUsed:2023-09-04T09:44:22Z, RecordPartitionTime:2023-09-04T09:44:22Z}  count = 905721  time = 189 Total = 4201902 FetchJobError = <nil> UpdateError = <nil>
Result = PollResponse{Id:01H9FS8C7G7Q87W0ARYZZMWD6A, ProcessAtTimeUsed:2023-09-04T09:44:22Z, RecordPartitionTime:2023-09-04T09:44:22Z}  count = 905800  time = 360 Total = 4202262 FetchJobError = <nil> UpdateError = <nil>
Result = PollResponse{Id:01H9FS8D6RAPE9V547N3PMSBB7, ProcessAtTimeUsed:2023-09-04T09:44:23Z, RecordPartitionTime:2023-09-04T09:44:23Z}  count = 905903  time = 403 Total = 4202665 FetchJobError = <nil> UpdateError = <nil>
Result = PollResponse{Id:01H9FS8D6RGWF2SRWK1Y4D6P21, ProcessAtTimeUsed:2023-09-04T09:44:23Z, RecordPartitionTime:2023-09-04T09:44:23Z}  count = 906001  time = 401 Total = 4203066 FetchJobError = <nil> UpdateError = <nil>

```


## Contributing

Contributions to the MySQL Backed Queue Interface are welcome. If you find any issues or have suggestions for improvements, please open an issue or submit a pull request on our GitHub repository.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.