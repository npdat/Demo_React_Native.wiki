There are many components or attributes, styles which are supported only one platform, team members should note them here during our work to notice when working on Cross-Platform development. The format rule will be:

    [h1 - Component Name] -> Should insert new Component Name when the component you want to notice is not in the current list
    Brief description
    OS support
    Solution -> Your solution to cross platform this component( Can empty)
    h2 - Attribute List -> List of attribute not supported on all platforms
        h3 - [Attribute Name]
        Brief description
        OS support
        Solution
    h2 - Style List -> List of attribute not supported on all platforms
        h3 - [Style Name]
        Brief description
        OS support
        Solution

***

# TextInput
## Description: 
    Use to handle text input from user
## OS support: 
    Both
## Attribute List
    Name: underlineColorAndroid, specify this attribute to 'transparent' to hide the underline text
    Description: Specify underline text color of TextInput

![No Image](https://i.stack.imgur.com/2we2H.png)

### OS support: 
   Only Android
### Solution: 
   iOS support by default