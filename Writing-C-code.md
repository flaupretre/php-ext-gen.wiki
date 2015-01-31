# Developer's guide [2] - Writing C code

## PHP to C type mapping

Your C code should use the types listed in the 'EG' column below. This is an essential key to extension portability.

| PHP | EG | EG macro  | PHP 5 | PHP 7 | HHVM |
|:---:|:--:|:---------:|:-----:|:-----:|:----:|
| bool | eg_bool | EG_BVAL() | long |   -   | ? |
| int | eg_int | EG_IVAL() | long | zend_long | ? |
| double | eg_float | EG_FVAL() | double | double | ? |
| string pointer | eg_string | EG_STRVAL() | char * | char * | ? |
| string size | eg_size | EG_STRLEN() | int | size_t | ? |
| array | eg_array | EG_ARRVAL() | HashTable * | HashTable * | ? |
| Resource ID | eg_reshandle | EG_RES_HANDLE() | int | int | ? |
| Resource type | eg_restype | EG_RES_TYPE() | int | int | ? |
| Resource pointer | void * | EG_RES_PTR() | void * | void * | ? |
| Resource | eg_resource | - | int | zend_resource * | ? |

## Function return value

There is no restriction on function return value type. The function code can implement its own logic to return any supported value type.

The macros below must be used to define the function's return value. You must execute only one call per function execution. Subsequent calls are ignored.

<table>
<tr>
<th>Macro</th>
<th>Comments</td>
</tr>

<tr>
<td>EG_RETVAL_NULL()</td>
<td>Sets null return value</td>
</tr>

<tr>
<td>EG_RETVAL_BOOL(eg_bool)</td>
<td>Sets boolean return value</td>
</tr>


<tr>
<td>EG_RETVAL_FALSE()<br>EG_RETVAL_TRUE()</td>
<td>Sets true/false as return value</td>
</tr>
<tr>
<td>EG_RETVAL_INT(eg_int)</td>
<td>Sets an integer return value</td>
</tr>

<tr>
<td>EG_RETVAL_FLOAT(eg_float)</td>
<td>Sets a floating-point numeric return value</td>
</tr>

<tr>
<td>EG_RETVAL_STRINGL(eg_string, eg_size, eg_bool dup)</td>
<td>Sets a string return value, providing explicit size. Use this macro if you know the size of your string. <p>
For binary strings (which may contain null chars), this macro is the one to use.<p>
The resulting string must be stored in dynamically allocated memory. In most cases, setting 'dup' to 1 allocates and copies the string content for you. If string memory is already dynamically allocated and under your control, you can transfer the string with dup=0. In this case, you must not modify anything relative to this pointer later nor free it.<p>
Never set a null dup value for string literals !
</td>
</tr>

<tr>
<td>EG_RETVAL_STRING(eg_string, eg_bool dup)</td>
<td>The same as EG_FUNC_RETVAL_STRINGL() but string size is computed using strlen(). Not binary-safe.</td>
</tr>

<tr>
<td>EG_RETVAL_ARRAY(eg_array, eg_bool dup)</td>
<td>Sets an array return value. This array must contain zval elements only<p>
As with strings, the array can be duplicated by setting a non-null dup parameter.</td>
</tr>

<tr>
<td>EG_RETVAL_RESOURCE(eg_resource)</td>
<td>Sets a resource return value. res is the result of a previous call to EG_RESOURCE_REGISTER().</td>
</tr>

<tr>
<td>EG_RETVAL_ZVAL(zval *)</td>
<td>It is also possible to return a zval which won't be modified by the php-ext-gen compatibility layer.<br>
This will be used when returning an unsupported type or when an underlying function returns a zval</td>
</tr>
</table>

Another set of macros exists. Their names are derived from the macros listed above by replacing 'RETVAL' with 'RETURN'. As their name implies, they set the return value, and, then exit from the function.


## Function arguments

Defining a argument with a 'zval' type allows user code to manage yet-unsupported types. A 'zval' argument is transmitted and returned (if passed by ref) as-is to/from user code. Every other types are abstracted to an intermediate structure used for input and output.

In the table below, the first column lists every type that can be set in a function's metadata

### Types ##

<table>
<tr>
<th>Type</th>
<th>Supports<br>pass<br>by ref</td>
<th>Supports<br>default<br>value</td>
<th>Possible<br>default<br>values</td>
<th>Built-in<br>default<br>value</td>
<th>Comments</td>
</tr>

<tr>
<td>zval</td>
<td>Yes</td>
<td>No</td>
<td bgcolor=lightgrey></td>
<td bgcolor=lightgrey></td>
<td>Used to delegate (yet) unsupported type management to user code</td>
</tr>

<tr>
<td>bool</td>
<td>Yes</td>
<td>Yes</td>
<td>EG_TRUE/<br>EG_FALSE</td>
<td>False</td>
<td>Null is received as 0</td>
</tr>

<tr>
<td>int</td>
<td>Yes</td>
<td>Yes</td>
<td>Integer</td>
<td>0</td>
<td>Null is received as 0</td>
</tr>

<tr>
<td>float</td>
<td>Yes</td>
<td>Yes</td>
<td>Numeric</td>
<td>0</td>
<td>Null is received as 0</td>
</tr>

<tr>
<td>string</td>
<td>Yes</td>
<td>Yes</td>
<td>String</td>
<td>NULL</td>
<td></td>
</tr>

<tr>
<td>array</td>
<td>Yes</td>
<td>No</td>
<td bgcolor=lightgrey></td>
<td bgcolor=lightgrey></td>
<td></td>
</tr>

<tr>
<td>resource</td>
<td>Yes</td>
<td>No</td>
<td bgcolor=lightgrey></td>
<td bgcolor=lightgrey></td>
<td></td>
</tr>

<tr>
<td>array|null</td>
<td>No</td>
<td>No</td>
<td bgcolor=lightgrey></td>
<td bgcolor=lightgrey></td>
<td></td>
</tr>

<tr>
<td>array|{bool/int/float/string}</td>
<td>No</</td>
<td>Yes</td>
<td>Same as 2nd member</td>
<td>Same as 2nd member</td>
<td>Null is received as 0</td>
</tr>

<tr>
<td>array|resource</td>
<td>No</</td>
<td>No</td>
<td bgcolor=lightgrey></td>
<td bgcolor=lightgrey></td>
<td>Any other type is received as an invalid resource</td>
</tr>
</table>

### Accessing argument values

The function body receives a pointer for each function argument. This pointer has the same name as the name the argument was declared with.

For arguments declared with type 'zval', the argument is a 'zval *'. The user code is totally responsible of the way it uses this zval. If the argument is passed by ref, the user code can change the value of this zval.

For other declared types, the transmitted argument is a pointer to an opaque structure and a set of macros can be used to retrieve the values and, in case of pass-by-ref, to write them back.

In case of mixed types, the 'EG_TYPE(arg)' macro allows to determine the type of the received argument. If argument is not mixed type, you don't have to check the received type.

Example: If argument type is 'array|string', this field can be equal to EG_IS_ARRAY or EG_IS_STRING. Depending on this value, you will use the corresponding macros below.</td>

<table>
<tr>
<th>If type is...</th>
<th>use...</th>
<th>C type</th>
<th>Comments</th>
</tr>

<tr>
<td>Bool</td>
<td>EG_BVAL(arg)</td>
<td>eg_bool</td>
<td></td>
</tr>

<tr>
<td>Int</td>
<td>EG_IVAL(arg)</td>
<td>eg_int</td>
<td></td>
</tr>

<tr>
<td>Float</td>
<td>EG_FVAL(arg)</td>
<td>eg_float</td>
<td></td>
</tr>

<tr>
<td>String</td>
<td>EG_STRVAL(arg)</td>
<td>eg_string</td>
<td>
The address of a dynamically-allocated memory buffer containing a null-terminated string argument</td>
</tr>

<tr>
<td>String</td>
<td>EG_STRLEN(arg)</td>
<td>eg_size</td>
<td>
String size</td>
</tr>

<tr>
<td>Array</td>
<td>EG_ARRVAL(arg)</td>
<td>eg_array</td>
<td></td>
</tr>

<tr>
<td>Resource</td>
<td>EG_RES_HANDLE(arg)</td>
<td>eg_reshandle</td>
<td>
Resource ID</td>
</tr>

<tr>
<td>Resource</td>
<td>EG_RES_TYPE(arg)</td>
<td>eg_restype</td>
<td>
Resource type</td>
</tr>

<tr>
<td>Resource</td>
<td>EG_RES_PTR(arg)</td>
<td>void *</td>
<td>
Resource pointer.<br> If NULL, the received resource is invalid. Must always be checked.</td>
</tr>

<tr>
<td>All</td>
<td>EG_ARG_IS_SET(arg)<br>EG_ARG_IS_UNSET(arg)</td>
<td>eg_bool</td>
<td>Whether arg was set by caller (can be false on optional arg only).<br>
Interesting in case of complex default value.</td></tr>

</table>

### Setting argument return values

To set the returned value of arguments passed by ref, use the macros below.

<b>Notes:</b>

* the returned value can be any type, whatever type was received.

* When an argument is passed by value, it is considered read-only, except if optional and not set by the caller. Using one of the macros below on a read-only argument will do nothing.

<table>
<tr>
<th>Macro</th>
<th>Comments</td>
</tr>

<tr>
<td>EG_ARG_SET_NULL()</td>
<td></td>
</tr>

<tr>
<td>EG_ARG_SET_BOOL(eg_bool)</td>
<td></td>
</tr>


<tr>
<td>EG_ARG_SET_FALSE()<br>EG_RETVAL_TRUE()</td>
<td></td>
</tr>
<tr>
<td>EG_ARG_SET_INT(eg_int)</td>
<td></td>
</tr>

<tr>
<td>EG_ARG_SET_FLOAT(eg_float)</td>
<td></td>
</tr>

<tr>
<td>EG_ARG_SET_STRINGL(eg_string, eg_size, eg_bool dup)</td>
<td></td>
</tr>

<tr>
<td>EG_ARG_SET_STRING(eg_string, eg_bool dup)</td>
<td></td>
</tr>

<tr>
<td>EG_ARG_SET_ARRAY(eg_array, eg_bool dup)</td>
<td></td>
</tr>

<tr>
<td>EG_ARG_SET_RESOURCE(eg_resource)</td>
<td>Sets a resource return value. res is the result of a previous call to EG_RESOURCE_REGISTER().</td>
</tr>

<tr>
<td>EG_ARG_SET_ZVAL(zval *)</td>
<td>It is also possible to set a zval which won't be modified by the php-ext-gen compatibility layer.<br>This must be used only when setting a type unsupported by php-ext-gen.</td>
</tr>
</table> 

