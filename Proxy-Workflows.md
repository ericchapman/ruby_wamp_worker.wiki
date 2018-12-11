The **Proxy** classes are intended to abstract the Redis communication into
types of actors who perform specific actions.  The actor types are *dispatchers*,
*requestors*, and *backgrounders* and are defined as follows

 - Dispatcher - A *dispatcher* is the object executing inside the **Runner** thread(s)
   whose responsibilities include
   - Maintaining the connection to the WAMP router using the **Wamp::Client** which
     executes on an Event Machine Loop
   - Dispatching WAMP "requests" and "events" to the appropriate handlers
   - Pushing background handler jobs to *backgrounders*
   - Receiving "call" and "publish" commands from *requestors*
   - Processing responses from *requestor* commands
   - Processing responses from *backgrounder* handlers
 - Requestor - A *requestor* is any object executing outside of the **Runner** that
   is making a "call" or "publish" request
 - Backgrounder - A *backgrounder* is a handler that has been pushed to Sidekiq
   for processing

## Runner Operation

The **Runner** spawns a side thread that will literally watch Redis for requests from
*requestors* and *backgrounders*.  To minimize the access to Redis, it uses the "brpop"
method which will block until a value is added to the Redis list(s) being watched.
Upon receiving a value, the thread will place it in a Ruby **Queue** object which is
designed to allow information to be passed between threads.

While the main **Runner** thread is executing, it will check the **Queue** on each tick
of the Event Machine to see if there is a command(s) to process and process them
accordingly.

Note that the main **Runner** thread will also increment a "tick" counter every second
which signals to the *requestors* if the worker is running in the event of a timeout.

## Command/Response Workflow

This workflow is used by a *requestor* to make a "call" or "publish" request to 
the *dispatcher*.  The flow is as follows

 - *requestor* performs a "push" operation with the following parameters
   - queue_name - The "command queue"
   - command - The command ("call" or "publish")
   - params - The parameters for the command (args/kwargs/etc.)
   - handle - A unique "response queue" name that the *dispatcher* will provide the response on
 - *requestor* blocks (with timeout) awaiting the response
 - meanwhile
   - *dispatcher* performs a "pop" operation and executes the command
   - *dispatcher* "pushes" the response to the "handle" queue
 - *requestor* "pops" the response and deletes the temporary "handle" queue

Note that if the request times out, a RuntimeError is triggered signaling whether
the timeout was because the response didn't return OR the worker is not running.