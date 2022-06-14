Xasu works like a state machine. Its status can be checked in the ```Status``` property of the Xasu tracker.

When Xasu awakes, it starts in the ```Uninitialized``` state. In this state traces could be enqueued but they won't be submitted.

To initialize Xasu there are three different posibilities: using AutoStart, using the ```Init``` method and using the ```Init``` method with custom configuration. Later in this page you can see more details on these topics.
During initialization, Xasu will create the different Trace Processors (https://github.com/e-ucm/xasu/wiki/Working-Modes) and initialize the Authorization protocols (https://github.com/e-ucm/xasu/wiki/Authorization-protocols).

If everything initializes correctly, Xasu will enter in ```Working``` state, where it is able to receive and process traces.
To send the traces, Xasu uses a asynchronous queue and a processing loop that is called every ```Processing Time``` seconds.

Finally, when the session finalizes, Xasu has to be finalized before closing the application. This finalization is required in order to flush the remaining traces or upload the pending backups. After finalization ends, Xasu will be in ```Finalized``` state.

If any error happens in any of the steps, Xasu will enter in ```Errored``` state, and details about the error can be found in the ```Status``` property.

The diagram below ilustrates the state machine diagram:

![Xasu State Machone](https://user-images.githubusercontent.com/3171485/173606029-a91a6fa2-6528-420a-9977-6dea16973834.png)
