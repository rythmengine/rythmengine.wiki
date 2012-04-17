<table>
<tr>
  <th>Feature</th>
  <th>Play-Groovy</th>
  <th>Rythm</th>
</tr>
<tr>
  <td>Imports</td>
  <td>N/A</td>
<td>@import ab.c.d, x.y.z foo.bar;<br/>
@import a.b.c, x.y.z\n ...<br/>
@import static x.y.z.*\n</td>
</tr>
<tr>
<td>Declare args</td>
<td>N/A</td>
<td>@args String a, boolean b(;|\n)</td>
</tr>

<tr>
<td>Expression</td>
<td>
${a.b.c()}<br/>
${"foo" + bar}<br/>
</td>
<td>
@a.b.c()<br/>
@("foo" + bar)<br/>
</td>
</tr>

<tr>
<td>Get</td>
<td>#{get 'name'}</td>
<td>@get("name")</td>
</tr>
<tr>

<tr>
<td>Set</td>
<td>#{set name:val}</td>
<td>@set(name:val)</td>
</tr>
<tr>

<tr>
<td>Render section</td>
<td>#{get 'paragraph'}</td>
<td>@renderSection("paragraph")</td>
</tr>
<tr>

<tr>
<td>Create section</td>
<td>#{set 'paragraph'}<br/>
some content<br/>
#{/set}
</td>
<td>@section("paragraph") {<br/>
some content<br/>
}
</td>
</tr>

<tr>
<td>If/ElseIf</td>
<td>#{if some-condition}<br/>
do this<br/>
#{/if}<br/>
#{elseif some-other-condition}<br/>
do that<br/>
#{/elseif}<br/>
#{else}<br/>
do nothing<br/>
#{/else}
</td>
<td>
@if(some-condition){<br/>
do this<br/>
} else if (some-other-condition) {<br/>
do that<br/>
} else {<br/>
do nothing<br/>
}

<tr>
<td>Loop</td>
<td>#{list items, as: 's'}
...
#{/list}</td>
<td>@for (String s: strings) {
...
}</td>
</tr>
<tr>
<td>Comments</td>
<td>*{
...
}*</td>
<td>@*
...
*@</td>
</tr>
<tr>
<td>One Line Comment</td>
<td>#//</td>
<td>@//</td>
</tr>
<tr>
<td>Code line</td>
<td>%{def s = ...}%</td>
<td>@{String s = ...;}</td>
</tr>
<tr>
<td>Reverse URL lookup</td>
<td>@{Application.index()}</td>
<td>@url(Application.index())</td>
</tr>

<tr>
<td>Absolute URL lookup</td>
<td>@@{Application.index()}</td>
<td>@fullUrl(Application.index())</td>
</tr>


<tr>
<td>i18n</td>
<td>&{'MSG_ID'}
&{msgId}</td>
<td>@msg("MSG_ID")
@(msgId)</td>
</tr>

<tr>
<td>Calling Tags</td>
<td>#{myTag defVal, var1: val1, .../}</td>
<td>@myTag(defVal, var1: val1, var2: val2 ...)</td>
</tr>

<tr>
<td>Calling Tag with body</td>
<td>#{myTag defVal ...}<br/>
tag body...<br/>
#{/myTag}
<td>@myTag(defVal ...) {<br/>
tag body ...<br/>
}
</table>