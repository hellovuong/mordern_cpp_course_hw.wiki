```
Author: hellovuong
Branch: hw_2
Commit: 9869338a07ab3fc1d9b28fb7dd54fc89b5d56033
```
# Test results
| Homework Name | Task Name | Test Name | Result |
|---|---|---|:---:|
| Example homework | Example task | Ls output test | ✅ |
|  | Copy of the example (fill me) | Ls output test | ✅ |
| Homework 1 | Print hello world | Build binary | ✅ |
|  |  | Output is correct | ✅ |
| Homework 2 | Fortune teller | Build binary | ✅ |
|  |  | Fortune telling checks out for you in spring | ❌ |

# Encountered errors

<details><summary><b>Homework 2 | Fortune teller | Fortune telling checks out for you in spring</b></summary>


**`Status code`** 13

**`Input`**
```
echo You spring fearless clever | ./fortune_teller
```

**`Output mismatch`**
```diff
--- Actual output

+++ Expected output

@@ -1,6 +1,6 @@

-Welcome to the fortune teller program! 
+Welcome to the fortune teller program!
 Please enter your name:
-Please enter the time of year when you were born: 
+Please enter the time of year when you were born:
 (pick from 'spring', 'summer', 'autumn', 'winter')
 Please enter an adjective:
 Please enter another adjective:

```

**`stdout`**
```
Welcome to the fortune teller program! 
Please enter your name:
Please enter the time of year when you were born: 
(pick from 'spring', 'summer', 'autumn', 'winter')
Please enter an adjective:
Please enter another adjective:

Here is your description:
You, the clever STL guru that eats UB for breakfast

```


--------

</details>

--------
With ❤️ from Homework Bot 🤖
