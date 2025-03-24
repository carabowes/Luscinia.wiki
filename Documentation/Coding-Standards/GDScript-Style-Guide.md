Keep individual lines of code under 100 characters.\
Keep inline comments short and use own line for longer comments.\
Always use one space around operators and after commas.\
Avoid leaving whitespace at end of a line of code.\
Use two line breaks between function definitions

**Naming conventions**

![image](uploads/770f04d212d6a1463ae0571e31aad972/image.png){width=306 height=411}

**Code order**

1. class_name
2. extends
3. signals
4. enums
5. constants
6. static variables
7. @export variables
8. remaining regular variables
9. @onready variables
10. _static_init()
11. other static methods
12. overridden built-in virtual methods:(_ready(),_process() etc)
13. remaining methods
14. sub classes