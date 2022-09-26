* Processes that display more information require more processes even if it is multiple of the same information type
* Individual processes can access many threads
* Everytime you open a new tab, that becomes a new process that is opened under the main process which
* Killing the main process kills all sub processes and subsequently every thread under the process
* Multiple processes can access the same thread as to not create unnecessary duplicates