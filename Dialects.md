<table>
<tr>
  <th>Feature</th>
  <th>Play-Groovy</th>
  <th>Rythm</th>
</tr>
<tr>
  <td>import</td>
  <td>
    #{import 'abc.b.c, x.y.z foo.bar' /}  
    #{import}  
    abc.b.c  
    x.y.z, foo.bar  
    static bar.foo.*  
    #{/import}
</td>
  <td>@import ab.c.d, x.y.z foo.bar;
@import a.b.c, x.y.z\n ...  
@import static x.y.z.*\n</td>
</tr>
<tr>
<td>Declare args</td>
<td>    #{args 'String a, boolean b'/}</td>
<td>@args String a, boolean b(;|\n)</td>
</tr>

<tr>
<td>Expression</td>
<td>
    ${a.b.c()}  
    ${"foo" + bar}
</td>
<td>
    @a.b.c()  
    @("foo" + bar)
</td>
</tr>
<tr>
<td>Get</td>
<td>#{get 'name'}</td>
<td>@get name</td>
</tr>
<tr>
<td>Loop</td>
<td>#{list items, as: 's'}
...
#{/list}</td>
<td>@for String s: strings
...
@</td>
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
<td>N/A</td>
<td>@String s = ...;</td>
</tr>
<tr>
<td>Reverse URL lookup</td>
<td>@{Application.index()}</td>
<td>@u_{Application.index()}</td>
</tr>

<tr>
<td>Absolute URL lookup</td>
<td>@@{Application.index()}</td>
<td>@u_{Application.index()}</td>
</tr>


<tr>
<td>i18b</td>
<td>&{'MSG_ID'}
&{msgId}</td>
<td>&{'MSG_ID'}
&{msgId}</td>
</tr>

<tr>
<td>Calling Tags</td>
<td>#{myTag defVal, var1: val1, .../}</td>
<td>@{myTag defVal, var1: val1, var2: val2 .../}</td>
</tr>
</table>