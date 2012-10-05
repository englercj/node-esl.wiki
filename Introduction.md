This library exposes 3 main classes:

 * `esl.Connection`
 * `esl.Event`
 * `esl.Server`
 * `esl.Parser` (Used internally for parsing the raw socket stream; __not for public use__)

Which implement the [ESLconnection](http://wiki.freeswitch.org/wiki/Event_Socket_Library#ESLconnection_Object)
and [ESLevent](http://wiki.freeswitch.org/wiki/Event_Socket_Library#ESLevent_Object) interfaces, respectively.
The `esl.Server` object is for creating a server to manage multiple "Outbound" connections; that is, multiple
`esl.Connection` objects coming _from_ FreeSWITCH. The `esl` object actually exported from this module is
considered to implement the [ESL Object](http://wiki.freeswitch.org/wiki/Event_Socket_Library#ESL_Object) interface.

You can read the documentation about the [Event Socket Library](http://wiki.freeswitch.org/wiki/Event_Socket_Library)
to understand what each function does. However, there are a couple caveats. This interface was meant to be blocking
in many different places, however due to the nature of node nearly _all_ are asynchronous (though some commands
such as `api` will still block on the freeswitch side, they are non-blocking on the node side).
