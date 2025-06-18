# Preview
구현된 자료구조의 사용 설명서 템플릿입니다.

아래 템플릿에서 [대괄호]로 표시된 부분을 각자 구현한 자료구조에 맞게 채워주세요. 예를 들어, [Data Structure Name]은 Stack, Queue 등으로, [Package Name]은 본인의 npm 패키지 이름으로 변경하면 됩니다.

---

# 🚀 Quick Start
```js
// Import the class from the library
import { [Data Structure Name] } from '[Package Name]';

// 1. Create a new instance
const myStructure = new [Class Name]();

// 2. Use its methods
// Example for a Stack:
myStructure.push(10);
myStructure.push(20);
console.log(myStructure.size()); // Output: 2

const topElement = myStructure.pop();
console.log(topElement); // Output: 20

console.log(myStructure.isEmpty()); // Output: false
```
---
# 🔑 Properties

| Property | Type | Description |
| :--- | :--- | :--- |
| `.size` | `number` | **[읽기 전용]** 자료구조에 저장된 요소의 총 개수를 반환합니다. |
| `[기타 속성]` | `[타입]` | `[속성에 대한 설명]` |


---

# ⚙️ Methods

| Method | Parameters | Returns | Description |
| :--- | :--- | :--- | :--- |
| `constructor()` | `(initialValues?: [Type][])` | `[ClassName]` | `[ClassName]`의 새 인스턴스를 생성합니다. 선택적으로 초기값을 전달할 수 있습니다. |
| `push()` | `(element: [Type])` | `void` | 자료구조의 끝에 새로운 요소를 추가합니다. |
| `pop()` | `void` | `[Type] \| undefined` | 자료구조의 마지막 요소를 제거하고 그 요소를 반환합니다. 비어있을 경우 `undefined`를 반환합니다. |
| `peek()` | `void` | `[Type] \| undefined` | 자료구조의 마지막 요소를 제거하지 않고 반환합니다. 비어있을 경우 `undefined`를 반환합니다. |
| `isEmpty()` | `void` | `boolean` | 자료구조가 비어있는지 여부를 확인하여 `true` 또는 `false`를 반환합니다. |
| `clear()` | `void` | `void` | 자료구조의 모든 요소를 제거합니다. |
| `[추가 메서드]` | `[매개변수]` | `[반환 타입]` | `[메서드에 대한 설명]` |

---

# ⏱️ Time & Space Complexity

#### Time Complexity (시간 복잡도)

| Operation | Average Case | Worst Case | Justification (이유) |
| :--- | :---: | :---: | :--- |
| **Access** | `[$O(n)$]` | `[$O(n)$]` | `[왜 해당 시간 복잡도가 나오는지 간단히 서술]` |
| **Search** | `[$O(n)$]` | `[$O(n)$]` | `[예: 특정 값을 찾기 위해 모든 요소를 순회해야 함]` |
| **Insertion** | `[$O(1)$]` | `[$O(1)$]` | `[예: 배열의 끝 또는 연결 리스트의 헤드/테일에 추가]` |
| **Deletion** | `[$O(1)$]` | `[$O(1)$]` | `[예: 스택의 pop 연산 등]` |

#### Space Complexity (공간 복잡도)

| Scenario | Complexity | Description |
| :--- | :---: | :--- |
| **Overall** | `[$O(n)$]` | 자료구조에 저장되는 요소의 수(`n`)에 비례하여 메모리 공간을 사용합니다. |