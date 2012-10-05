Below is a comprehensive list of the events that the library can emit, along with parameters, and description.

Both the `esl.Connection` and `esl.Server` objects use [`EventEmitter2`](https://github.com/hij1nx/EventEmitter2)
to send namespaced events. For example every event raises the `esl::event::EVENT_NAME::EVENT_UUID` event, where
`EVENT_NAME` is the name of the event and `EVENT_UUID` is the uuid of the event. Listening to `esl::event::**` will
give you every event with any name with any uuid; whereas `esl::event::MESSAGE::*` will give you only each MESSAGE
event, reguardless of uuid.

Note that two asterisks (`'**'`) with match anything accross multiple delimiters (`'::'`); while one asterisk does
not match accross delimiters. That is `esl::**` will match `esl::connect`, `esl::event::EVENT_NAME`, etc.; while
`esl::*` will only match `esl::connect`, `esl::ready`, and `esl::end`

#### `esl.Connection` Events

Here is the event list (with some wildcards) in the form of `event_name(param1 {type1}, ..., paramN {typeN})`:

<dl>
    <dt><code>error(err {Error})</code></dt>
    <dd>An error has occurred, this is not namespaced to <code>esl::</code> as to match node's error event system</dd>

    <dt><code>esl::connect()</code></dt>
    <dd>The connection has connected to FSW, but has not authenticated.</dd>

    <dt><code>esl::ready()</code></dt>
    <dd>The connection is ready; it is both connected and authenticated.</dd>

    <dt><code>esl::end()</code></dt>
    <dd>The connection to FreeSWITCH has closed</dd>

    <dt><code>esl::**([evt {esl.Event}])</code></dt>
    <dd>Will pick up any esl event emitted from the Library, including <code>connect</code> and other events with no parameters</dd>

    <dt><code>esl::event::**(evt {esl.Event})</code></dt>
    <dd>Called each time an event is picked up from FSW by the Client</dd>

    <dt><code>esl::event::EVENT_NAME::*(evt {esl.Event})</code></dt>
    <dd>Each event is emitted on this channel where <CODE>EVENT_NAME</CODE> is the Event's <code>Event-Name</code> header value</dd>

    <dt><code>esl::event::EVENT_NAME::EVENT_UUID(evt {esl.Event})</code></dt>
    <dd>Each event is emitted with a UUID, the <CODE>EVENT_UUID</CODE> is determined by first checking for a <code>Job-UUID</code> (background job uuid), then <code>Unique-ID</code> (channel uuid), and finally the <code>Core-UUID</code>\
 (message's uuid). This to track a particular job, channel, or message stream.</dd>

    <dt><code>esl::event::auth::*([evt {esl.Event}])</code></dt>
    <dd>Picks up any auth event, whether it is <code>request</code>, <code>success</code>, or <code>fail</code></dd>

    <dt><code>esl::event::auth::request(evt {esl.Event})</code></dt>
    <dd>FSW has requested authentication from the Library; The Library with auth for you.</dd>

    <dt><code>esl::event::auth::success()</code></dt>
    <dd>Authentication with FSW has passed; the `readyCallback`, if specified, is also called.</dd>

    <dt><code>esl::event::auth::fail()</code></dt>
    <dd>Authentication with FSW has failed</dd>

    <dt><code>esl::event::command::reply(evt {esl.Event})</code></dt>
    <dd>A reply to an issued command has come back</dd>

    <dt><code>esl::event::api::response(evt {esl.Event})</code></dt>
    <dd>A response to an issued api command has come back</dd>

    <dt><code>esl::event::log::data(evt {esl.Event})</code></dt>
    <dd>A log event from FSW</dd>

    <dt><code>esl::event::disconnect::notice(evt {esl.Event})</code></dt>
    <dd>FSW has notified the library it will be disconnected</dd>

    <dt><code>esl::event::raw::*(evt {esl.Event})</code></dt>
    <dd>Captures any raw event that had a Content-Type the Library did not parse</dd>

    <dt><code>esl::event::raw::CONTENT_TYPE(evt {esl.Event})</code></dt>
    <dd>Any Content-Type not parsed by the library is emmited on this channel, where `CONTENT_TYPE` is the Event's `Content-Type` header value</dd>
</dl>

#### `esl.Server` Events

Here is the event list in the form of `event_name(param1 {type1}, ..., paramN {typeN})`:

<dl>
    <dt><code>connection::open(connection {esl.Connection})</code></dt>
    <dd>FreeSWITCH has opened a connection to the server, however the connection object is not ready to be used yet</dd>

    <dt><code>connection::ready(connection {esl.Connection})</code></dt>
    <dd>A newly opened connection is now ready to be used</dd>

    <dt><code>connection::close(connection {esl.Connection})</code></dt>
    <dd>A connection has been closed</dd>
</dl>