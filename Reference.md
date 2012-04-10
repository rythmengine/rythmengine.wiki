#PlayRythm Reference


##Built-in Tags


### <a name="msg">msg</a>

Lookup message string.

    @msg("validation.required")

The above has the same effect of the following groovy template code:

    &('validation.required')

You can also pass parameters:

    @msg("some.message", "param1")

### <a name="url">url</a>

Reverse lookup URL.

    @url(Application.index)

The above code is equal to the following groovy template code:

    @{Applicaiton.index}

You can also reverse lookup static url

    @url(/public/javascripts/myscript.js)

### <a name="fullUrl">fullUrl</a>

Absolute reverse lookup URL.

    @fullUrl(Applicaiton.index)

The above code is equal to the following groovy template code:

    @@{Application.index}

### <a name="args">args</a>

The `args` tag declare variables used in the template.

    @args String var1, int var2, ...;

`args` is one of few tags that are not invoked in
`tag(...) style. At the moment please use ";" to terminate `args@
statement. This limitation will be removed in the future, and line-break
could be an natural way to terminate the statement

You can have any arbitrary number of `args` statement in any where of
your template, all variables declared will be effective in your
template.

### <a name="authenticityToken">authenticityToken</a>

This is a clone of the
[authenticityToken](http://www.playframework.org/documentation/1.2.4/tags#authenticityToken)
tag in Play’s groovy template.

    @authenticityToken()

Rendered as:

    <input type="hidden" name="authenticityToken"
        value="1c6d92fed96200347f06b7c5e1a3a28fa258ef7c">

### <a name="authenticityTokenValue">authenticityTokenValue</a>

Use `authenticityTokenValue` when you want to put the authenticity token
value inside a javascript code in your view:

    $.post("@url(User.save())",
        {authenticityToken: '@authenticityTokenValue()', ...},
        function(data){...});

Rendered as:

    $.post("/user/save",
        {authenticityToken: "1c6d92fed96200347f06b7c5e1a3a28fa258ef7c", ...},
        function(data){...});

### <a name="cache">cache</a>

Caches the tag body using the `play.cache.Cache` API, for the cache key
specified by the tag parameter/

    @cache("startTime") {
        @(new java.util.Date())
    }

The body is cached indefinitely by default, but you can specify an
expiration duration with the for parameter.

    @cache("currentTime", "3s") {
        @(new java.util.Date())
    }

### <a name="cacheOnProd">cacheOnProd<a>

Same as [cache](#cache), but cache happens only when `play.Play.mode` is
“`prod`”.

### <a name="doLayout">doLayout</a>

Used with template inheritance, this tag inserts the evaluated
sub-template’s contents.

    <!-- common header here -->
    <div id="content">
        @doLayout()
    </div>
    <!-- common footer here -->

`doLayout` tag has an alias called [renderBody](#renderBody)

See also [template inheritance](user_guide#inheritance)

### <a name="error">error</a>

Outputs the validation error message, if present, for the field
specified by the tag parameter.

    @error("user.name")

You can use the optional parameter to use a different field’s error
message. This is useful when you want several fields to share a common
error message.

    @error("contact.street", "contact.address")
    @error("contact.city", "contact.address")
    @error("contact.country", "contact.address")

### <a name="errorClass">errorClass</a>

Outputs the text `hasError` if there is a validation error for the field
specified by the tag parameter. This is useful for setting a CSS class
for input fields with errors:

    <input name="name" class="@errorClass("name")">

which is equivalent to:

    <input name="name" class="@(play.data.validation.Validation.hasError("name") ? "hasError" : '')">

### <a name="errorList">errorList</a>

Corresponding to Groovy template’s
[errors](http://www.playframework.org/documentation/1.2.4/tags#errors).
Iterates over the current validation errors.

    <ul>
    @errors() {
        <li>@error</li>
    }

The tag defines implicit variables in its body.

-   `error`, the error
-   `error_index`, the error’s index, starting at 1
-   `error_isLast`, true for the last element
-   `error_isFirst`, true for the first element
-   `error_parity`, alternates between `odd` and `even`

<!-- -->

    <table>
    <tr><th>#</th><th>Error</th></tr>
    @errorList() {
        <tr class="@error_parity"><td>@error_index</td><td>@error</td></tr>
    }
    </table>

You can also use the optional field parameter, or just the default
parameter, to filter only the errors belonging to a certain field.

    <ul>
    @errorList("myField") {
        There where errors with the field myField<br />
        <li>@error</li>
    }
    </ul>

### <a name="escape">escape</a>

Mark a block of template code default escape scheme:

bc.`escape("JS"){
alert("Hello Rythm");
}

The above code set the default escape to `JavaScript`. The parameter passed to `escape
() could be one of the following:

1.  RAW - do not escape. Same effect with
    <a href="#raw"><code>`raw()</code></a>
    # CSV - escape as csv format
    # HTML - escape as html format
    # JS | JavaScript - escape as JavaScript format
    # JAVA - escape as Java format
    # XML - escape as XML format

    Note

    * the parameter is case insensitive.
    * if no parameter is passed, then it default to HTML
    * you pass the parameter within quotation mark or not

    h3. <a name="extends">extends</a>

    Makes the template inherit another template.

    bc. `extends (/main.html)

or

    @extends("/main.html")

You can pass parameter to extended template if the there are arguments
declared.

Suppose you have a parent template defined as:

    @args String style;
    <div class="panel @style">
        @renderBody()
    </div>

And in your extending template, you pass the argument style as:

    @extends(panel.html, style: "span4")

or pass by position:

    @extends(panel.html, "span4")

### <a name="debug">debug<a>

You can use `debug` tag to output debug message to your log file or
screen:

    @debug("this is a debug message for %s", myvar)

### <a name="for">for</a>

Use `for` to iterate a collection of objects. The synatx is the same as
for loop in Java language:

    <ul>
    @for (Product product: products) {
        <li>@product</li>
    }

The tag defines implicit variables in it’s body. The variable names are
prefixed with loop variable name:

-   `name_index`, the item’s index, start with 1
-   `name_isFirst`, true for the first element
-   `name_isLast`, true for the last element
-   `name_parity`, alternates between `odd` and `even`
-   `name_size`, the size of the collection

<!-- -->

    <ul>
    @for (Product product: products) {
        <li class="@product_parity">@product_index. @product</li>
        @(product_isLast ? "" : "-")
    }
    </ul>

You can also use the second form of <code>`for</code> tag:

bc.<ul>
`for (int i = 0; i < 6; ++i) {\

<li>
the current index is `i</li>
}

h3. <a name="get">get</a>

Retrieves value defined with a "set":#set tag. You may use the get/set mechanism to exchange values between templates, layouts and sub-templates.

bc. <head>
    <title>`get (“title”)

</title>
</head>
You can provide a default value in the following way, which will display
“Homepage”, if title has not been specified:

    <head>
        <title>@get("title": "Homepage")</title>
    </head>

### <a name="if">if-elseif</a>

Evaluates a given test, and if true, evaluate the tag body. The syntax
is the same as `if` clause in Java language

    @if ("en".equals(user.countryCode)) {
        Connect user is @user
    }

You can also use `else` clause:

    @if (null != user) {
        Connected user is @user
    } else {
        Please log in
    }

or `else if` clause

    @if (tasks.size() > 1) {
        Busy tasklist
    } else if (tasks.size() > 0) {
        One task in the list
    } else {
        Nothing to do
    }

### <a name="renderBody">renderBody</a>

`renderBody` is an alias of [doLayout](#doLayout).

### <a name="renderSection">renderSection</a>

Used with template inheritance, this tag inserts the evaluated
sub-template’s contents defined with [section](#section) tag

    <div id="sidebar">
        @renderSection("sidebar")
    </div>

### <a name="section">section</a>

Define a block of template to be output in parent template’s named
section.

    @section sidebar {
        <ul>
            <li><a href="#">Link one</li>
            <li><a href="#">Link two</li>
        </ul>
    }

### <a name="set">set</a>

Define a value which can be retrieved in the same template or any layout
with the [get](#get) tag.

    @set(title: "Admin")
    @set(style: "span6")

You can use any expression in `set` tag

    @set(title:"Profile of " + user.login)

Unlike
“set”\#[http://www.playframework.org/documentation/1.2.4/tags\#set](http://www.playframework.org/documentation/1.2.4/tags#set)
tag in Groovy template engine, Rythm `set` tag does not accept tag body.
You can use [section](#section) tag to achieve the same result.

### <a name="tag">tag</a>

Define an inline tag used in the same template, parent template or child
template.

    @tag sayHi(String who) {
        Hi @who
    }

To use the tag defined just follow the common way:

    @sayHi("Play!framework")

or pass argument by name:

    @sayHi(who: "Play!framework")

### <a name="raw">raw</a>

Mark a block of template code that by default output raw data for
expression:

    @{
    String body = "<p>some news</p";
    }
    @raw() {
    @body
    }

The above code basically equals to

    @{
    String body = "<p>some news</p>";
    }
    @body.raw()

### <a name="verbatim">verbatim</a>

Define a block of code that not to be parsed by Rythm.

    @verbatim() {
        OK, anything inside this block is not parsed: @someTag, @someExpression, etc
    }

PlayRythm Configuration
-----------------------

PlayRythm provides all default configuration settings that cater for
most common use cases.

  configuration                  description                                                  default value
  ------------------------------ ------------------------------------------------------------ -----------------------------------------
  `rythm.mode`                   set rythm template engine to run in dev or prod mode         the value of play.mode
  `rythm.compactOutput`          remove redundant space and line breaks                       true in prod mode and false in dev mode
  `rythm.enableJavaExtensions`   enable “Java extension parsing”:user*guide\#java*extension   true
  `rythm.default.engine`         Indicate which template should be used as default            system (i.e. groovy)

<a name="resource">See Also</a>
-------------------------------

1.  [Integrate PlayRythm into your Play project](integration)
2.  [Rythm Template User guide](user_guide)
