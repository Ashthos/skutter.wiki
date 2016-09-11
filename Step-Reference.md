# Reference

## Logical Operations

### When
* [[Clicking|steps-html-click]]
* [[Typing Text|steps-html-type]]
* [[Pressing Keys|steps-html-type-key]]
* Checking or Unchecking checkboxes or radio buttons
* Selecting items in dropdowns
* Clearing a textbox
* [[Inspecting a page element|steps-inspect-start]]
* [[Removing an inspection|steps-inspect-end]]
* [[Taking screenshots|steps-screenshot]]

### Then
* Checking text values
* Checking unicode text values
* Checking the 'value' of a dropdown|checkbox etc
* Checking if an element is disabled

## Sample Step Reference

These lists are not exhaustive, find more detail in each steps specification.

Steps that allow interaction with the rendered Html page. 

### When
* [[When|steps-html-click]] I click on the \<identifier\> element
* [[When|steps-html-type]] I type "\<text\>" into the \<identifier\> textbox
* [[When|steps-html-type-key]] I type \<key\> into the \<identifier\>
* When I check the \<identifier\> checkbox
* When I uncheck the \<identifier\> checkbox
* When I select the "\<option title\>" option in the \<identifier\> dropdown
* When I select the blank option in the \<identifier\> dropdown
* When I clear the \<identifier\> textbox
* [[When|steps-inspect-start]] I am inspecting the \<identifier\> structure
* [[When|steps-inspect-end]] I am no longer inspecting the \<identifier\> structure
* [[When|steps-screenshot]] I take a screenshot

### Then
* Then the \<identifier\> text is empty
* Then the \<identifier\> text is not empty
* Then the \<identifier\> text is "\<text\>"
* Then the \<identifier\> text is unicode "\<text\>"
* Then the \<identifier\> value is "\<text\>"
* Then the \<identifier\> value is empty
* Then the \<identifier\> textbox is disabled