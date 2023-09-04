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
- `Poll(ctx context.Context, req PollRequest) (*PollResponse, error)`: Retrieve and execute a job immediately.
- `FetchJobDetails(ctx context.Context, req JobDetailsRequest) (*JobDetailsResponse, error)`: Get detailed information about a specific job.
- `MarkJobFailedAndScheduleRetry(ctx context.Context, req MarkJobFailedWithRetryRequest) (*MarkJobFailedWithRetryResponse, error)`: Mark a job as failed and schedule it for retry.
- `MarkJobCompleted(ctx context.Context, req MarkJobCompletedRequest) (*MarkJobCompletedResponse, error)`: Mark a job as completed.

## Usage Examples

Here are some examples of how to use the MySQL Backed Queue Interface in your Go application:

```go
// Schedule a job
scheduleRequest := ScheduleRequest{
    // Provide job details here
}
response, err := queue.Schedule(ctx, scheduleRequest)

// Poll and execute a job immediately
pollRequest := PollRequest{
    // Specify polling parameters here
}
response, err := queue.Poll(ctx, pollRequest)

// Fetch job details
jobDetailsRequest := JobDetailsRequest{
    // Provide job ID here
}
details, err := queue.FetchJobDetails(ctx, jobDetailsRequest)

// Mark a job as failed and schedule for retry
retryRequest := MarkJobFailedWithRetryRequest{
    // Specify job ID and retry parameters here
}
response, err := queue.MarkJobFailedAndScheduleRetry(ctx, retryRequest)

// Mark a job as completed
completedRequest := MarkJobCompletedRequest{
    // Specify job ID here
}
response, err := queue.MarkJobCompleted(ctx, completedRequest)
```

## Contributing

Contributions to the MySQL Backed Queue Interface are welcome. If you find any issues or have suggestions for improvements, please open an issue or submit a pull request on our GitHub repository.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.