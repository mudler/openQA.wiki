## can\_be\_duplicated

- Arguments: none
- Return value: 1 if a new clone can be created. undef otherwise.

Checks if a given job can be duplicated - not cloned yet and in correct state.

## duplicate

- Arguments: optional hash reference containing the key 'prio'
- Return value: hash of duplicated jobs if duplication suceeded,
                    undef otherwise

Clones the job creating a new one with the same settings and linked through
the 'clone' relationship. This method uses optimistic locking and database
transactions to ensure that only one clone is created per job. If the job
already have a job or the creation fails (most likely due to a concurrent
duplication detected by the optimistic locking), the method returns undef.

Rules for dependencies cloning are:
for PARALLEL dependencies:
\- clone parents
 + if parent state is SCHEDULED, just create dependency
 + if parent is clone, find the latest clone and clone it
\- clone children
 + if clone state is SCHEDULED, route child to us (remove original dependency)
 + if child is DONE, ignore. Dependency is transitivelly preserved by depending on parent's clone's origin
 + if child is clone, find the latest clone and clone it

for CHAINED dependencies:
\- do NOT clone parents
 + create new dependency - duplicit cloning is prevented by ignorelist, webui will show multiple chained deps though
\- clone children
 + if clone state is SCHEDULED, route child to us (remove original dependency)
 + if child is clone, find the latest clone and clone it

## auto\_duplicate

- Arguments: HASHREF { dup\_type\_auto => SCALAR, retry\_avbl => SCALAR }
- Return value: ID of new job

Handle individual job restart including associated job and asset dependencies. Note that
the caller is responsible to notify the workers about the new job - the model is not doing that.

I.e.
    $job->auto\_duplicate;
    notify\_workers;

## carry\_over\_bugrefs

carry over bugrefs (i.e. special comments) from previous jobs to current
result in the same scenario.

## done

Finalize job by setting it as DONE.

Accepted optional arguments:
  newbuild => 0/1
  result   => see RESULTS

newbuild set marks build as OBSOLETED
if result is not set (expected default situation) result is computed from the results of individual
test modules
