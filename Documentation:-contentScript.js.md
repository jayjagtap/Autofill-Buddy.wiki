## Javascript Functions and their use cases for contentScript.js

|No| Function Name | Use Case|
| --- | --- | --- |
|1| tryStoreValue() | Stores values entered by user in chrome.storage.sync for future retrieval|
|2| addListenerToType(type) | Add listener Event for keydown event where element parameter:type ==> currently text and textarea |
|3| addListenersToTypes(types)) | call addListenerToType(type) for all elements in parameter: list type |
|4| tryModifyInput | detect keydown event when user press character: . and call tryParse when event happens |
|5| async function tryParse(element) | parse string value from parameter: element after keydown event has been detected. Done asynchronously|
|6| getValue(key) | Retrieve value from chrome.storage.sync based on parameter: key passed|
|7| tryReplace(element, starting, ending) | replace value for HTML element with a string based on parameters: element, starting , ending|
 

