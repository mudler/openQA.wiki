## job\_set\_waiting

mark job as waiting. No error check. Meant to be called from worker!

## job\_set\_running

mark job as running. No error check. Meant to be called from worker!

## job\_restart

- Arguments: SCALAR or ARRAYREF of Job IDs
- Return value: ARRAY of new job ids

Handle job restart by user (using API or WebUI). Job is only restarted when either running
or done. Scheduled jobs can't be restarted.
