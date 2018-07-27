Welcome to the dabbleInCode wiki!

Jewels and Stone

// -- Using sets, and std algo is an overkill for simple solution. Takes about 8ms on leetcode, double that of average solution!!.. Code good to show off STL, but not efficient.

`class Solution {`
`public:`
    `int numJewelsInStones(string J, string S) {`
        `const std::set<char> Jewels(J.begin(), J.end());`
        `auto myFunc = [Jewels = Jewels](const char s) { return Jewels.count(s);};`
        `return std::count_if(S.begin(), S.end(), myFunc);`
    `}`
`};`