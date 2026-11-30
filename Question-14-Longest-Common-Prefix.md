# Java-DSA-Daily-Practice

## Question 14: Longest Common Prefix

Write a function to find the longest common prefix string amongst an array of strings.

If there is no common prefix, return an empty string `""`.

### Examples

```text
Input: strs = ["flower","flow","flight"]
Output: "fl"
```

```text
Input: strs = ["dog","racecar","car"]
Output: ""
```

### Java Solution

```java
class Solution {
    public String longestCommonPrefix(String[] strs) {
        String prefix = strs[0];

        for (int i = 1; i < strs.length; i++) {
            while (!strs[i].startsWith(prefix)) {
                prefix = prefix.substring(0, prefix.length() - 1);

                if (prefix.isEmpty()) {
                    return "";
                }
            }
        }

        return prefix;
    }
}
```

### Approach

1. Take the first string as the initial prefix.
2. Compare it with every other string.
3. If the current string does not start with the prefix, remove the prefix's last character.
4. Continue until the prefix matches or becomes empty.
5. Return the longest common prefix found.

### Complexity Analysis

- **Time:** `O(n × m)` approximately, where `n` is the number of strings and `m` is the length of the first string.
- **Space:** `O(m)` for the prefix string operations.

### Topics

String, Prefix, String Matching
