# How It Works

## Database Schema

### Tables

- `checkpoints` - tracks the progression of all the checkpoints in the system. Checkpoints belong to a subscription group, and subscription checkpoints are tracked by stream. System checkpoints - `$global` - are distinguished by the `$` prefix for the name or stream name. The `stream_version` indicates the max currently known position of the stream that the checkpoint refers to, whereas the `stream_position` is the current max position Beckett has processed. As Beckett gets caught up processing the stream these two values will converge. A checkpoint where the stream position is behind the stream version will be in a status of `lagging`. In order to avoid issues with long-running transactions checkpoints are reserved for processing - `status = 'reserved'` and reservations will timeout - `reserved_until` - after a period of time dictated by the subscription option `ReservationTimeout`, which defaults to 5 minutes. A secondary process runs on an interval configured by the subscription option `ReservationRecoveryInterval` to recover any reservations that have expired and make them available for processing once again.
- `messages` - when using Beckett as a message store this is where messages will be persisted. Messages are written to streams identified by a `stream_name`. They have a `global_position` that is their position within the entire log as well as a `stream_position` which is their position within the stream they were written to. Message data and metadata are stored as `jsonb`.
- `recurring_messages` - storage for recurring messages - the stream name to write them to along with information about the message itself and a `cron_expression` that dictates when the message should be written to that stream.
- `retries` - when an error occurs processing a checkpoint a retry is started, which means the checkpoint is no longer available for processing. Subscriptions can be configured with a max retry count policy that dictates how many times a retry can occur. Exponential backoff is employed to wait longer and longer between retries. Similar to checkpoints retries are reserved for processing - `status = 'reserved'` - with a reservation timeout - `reserved_until` - based on the subscription option `ReservationTimeout`. A secondary process runs on an interval configured by the subscription option `ReservationRecoveryInterval` to recover any reservations that have expired and make them available for processing once again.
- `retry_events` - as retries progress any related events get written here - individual attempts, status changes like succeeded or failed, manual retry requests, and so on.
- `scheduled_messages` - messages scheduled to be sent in the future are stored here. This is a similar schema to `recurring_messages` but with a `deliver_at` timestamp instead of a cron expression.
- `subscriptions` - names of subscriptions organized by groups. This table also tracks whether the subscription has been `initialized`. If a new subscription is added to an already running system then it might need to be initialized based on it's `StartingPosition` configuration. If it is set to start from `Latest` then a new subscription will be immediately marked as initialized and only process new messages going forward. A subscription set to `Earliest` will need to be initialized, a process which reads the entire messages in batches and determines what streams apply to the subscription (based on the configured category or message types) and creates checkpoints for each one. A temporary checkpoint is created to track the progress of the initialization procedure with the group name, the name of the subscription and the stream name `$initialization`. Once complete Beckett will take a lock on the global checkpoint for the group, delete the temporary initialization checkpoint, and set the subscription to initialized, and then release the global checkpoint lock. This ensures that no new messages are read from the global stream that might apply to the newly added subscription that would otherwise be missed. Once the lock is released the system can proceed and will start processing the checkpoints for the subscription.

### Functions

- `add_or_update_recurring_message` - upsert a recurring message by name. This allows you to configure a recurring message and then update it as necessary over time - update the cron expression, the stream name or message itself.
- `add_or_update_subscription` - upsert a subscription in a group by name. This is used internally by the subscription bootstrapping startup sequence.
- `append_to_stream` - when using the Beckett message store this is the function that is called when you append to a stream. It accepts similar arguments to the version you'd call in code - stream name, expected version, and an array of one or more messages to append to that stream. The first step is to lock the stream so that it's not being updated by any other callers. Then we establish the current version of the stream in order to perform optimistic concurrency checks as dictated by the expected version. If the expectation is that the stream does not exist, and the stream version is greater than zero, an error will be raised. If the expectation is only that the stream exists - not that it's at a specific version - and the current version is zero then an error will occur. If we expect that the stream is at a specific version and that version doesn't match, error. Finally the option `Any` means that the stream could be started or appended to during this call - we don't care either way. The message(s) are then written to the database in the order they were supplied, with an incrementing stream version applied to each accordingly. A Postgres notification is sent to notify listeners that new messages are available in the message store, and the new version of the stream is returned to the caller. If you are not using Postgres notifications then the `pg_notify` call is effectively a no-op since there are no listeners at that point.
- `cancel_scheduled_message`
- `ensure_checkpoint_exists`
- `get_next_uninitialized_subscription`
- `get_recurring_messages_to_deliver`
- `get_scheduled_messages_to_deliver`
- `get_subscription_failed_count`
- `get_subscription_lag`
- `get_subscription_retry_count`
- `lock_checkpoint`
- `read_global_stream`
- `read_stream`
- `record_checkpoint`
- `record_checkpoints`
- `record_retry_event`
- `reserve_checkpoint`
- `reserve_next_available_checkpoint`
- `reserve_next_available_retry`
- `schedule_message`
- `set_subscription_to_initialized`
- `stream_category`
- `stream_hash`
- `update_checkpoint_status`
- `update_recurring_message_next_occurrence`