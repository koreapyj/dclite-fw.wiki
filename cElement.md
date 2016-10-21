cElement는 새로운 element 또는 텍스트 노드를 생성하고 노드에 삽입하거나 기존 노드를 치환합니다.

# 문법
<pre>var <i>insertedNode</i> = cElement(<i>tagName</i>, <i>insertReference</i>[, <i>property</i>, <i>onclick</i>]);</pre>

## Parameters
**tagName**

&nbsp;&nbsp;&nbsp;&nbsp;생성할 element의 태그입니다.

&nbsp;&nbsp;&nbsp;&nbsp;null, false, "" 등 not 연산자(!)에 의해 false로 간주되는 값이 설정될 경우 TextNode로 삽입됩니다. 이 경우 property에는 string만 올 수 있으며 onclick은 무시됩니다.

**insertReference**

&nbsp;&nbsp;&nbsp;&nbsp;삽입 위치입니다.

&nbsp;&nbsp;&nbsp;&nbsp;**insertReference**가 element일 경우 생성할 element를 insertReference의 아래에 마지막 자식 노드로 삽입합니다.

&nbsp;&nbsp;&nbsp;&nbsp;**insertReference**가 배열일 경우 삽입 동작은 **insertReference**[1]의 값에 따라 달라집니다:

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**insertReference**[1]이 숫자일 경우 생성할 element는 **insertReference**[0]의 **insertReference**[1]번째 자식 뒤에 삽입됩니다.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**insertReference**[1]이 "next"일 경우 생성할 element는 **insertReference**[0]의 뒤에 삽입됩니다.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**insertReference**[1]이 "replace"일 경우 **insertReference**[0]을 치환하여 삽입됩니다.

**예제 1. old_element를 치환하는 경우**
<pre>
// old_element는 사라지고 old_element의 자리에 new_element가 삽입됩니다.
var new_element = cElement("div", [old_element, "replace"]);
</pre>

**예제 2. reference_element의 뒤에 삽입하는 경우**
<pre>
// reference_element의 자식으로 삽입되는 것이 아니라 reference_element의 부모의 자식으로 old_element 뒤에 삽입됩니다.
var new_element = cElement("div", [reference_element, "next"]);
</pre>

**property**

&nbsp;&nbsp;&nbsp;&nbsp;생성할 element의 속성입니다.

&nbsp;&nbsp;&nbsp;&nbsp;**property**가 string이면 TextContent로 삽입됩니다.

&nbsp;&nbsp;&nbsp;&nbsp;**property**가 object면 해당하는 속성으로 삽입됩니다.

**예제 3. 새 element의 속성을 설정하기**
<pre>
var new_element = cElement("div", insert_reference, {textContent:"New node", className:"myDiv"});
</pre>

**onclick**

&nbsp;&nbsp;&nbsp;&nbsp;click 이벤트 callback입니다.

## Return value
생성된 element를 반환합니다.