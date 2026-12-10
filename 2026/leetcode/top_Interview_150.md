# 面试经典 150 题

一些题目以前做过了，这里只记录部分新题

## 88. 合并两个有序数组

从后面往前面填充，这样就不会冲突了

````cpp
void merge(vector<int>& nums1, int m, vector<int>& nums2, int n) {
    if(n == 0) return;
    int p1 = n - 1, p0 = m - 1;
    for(int i = m + n - 1; i >= 0; i--){
        if(p1 < 0) return;
        if(p0 < 0){
            while(p1 >= 0){
                nums1[i--] = nums2[p1--];
            }
            return;
        }
        if(nums1[p0] < nums2[p1]) nums1[i] = nums2[p1--];
        else nums1[i] = nums1[p0--];
    }
}
````

[灵神题解](https://leetcode.cn/problems/merge-sorted-array/solutions/2385610/dao-xu-shuang-zhi-zhen-wei-shi-yao-dao-x-xxkp)，思路清晰，代码简洁

## 27. 移除元素

模拟的过程是栈

````cpp
int removeElement(vector<int>& nums, int val) {
    int s = 0;
    for(int x : nums){
        if(x != val){
            nums[s++] = x;
        }
    }
    return s;
}
````

## 26. 删除有序数组的重复项

与前一个相比是否相同

````cpp
int removeDuplicates(vector<int>& nums) {
    int s = 0; 
    int prev = INT_MAX;
    for(int x : nums){
        if(x != prev){
            prev = x;
            nums[s++] = x;
        }
    }
    return s;
}
````

[灵神题解](https://leetcode.cn/problems/remove-duplicates-from-sorted-array/solutions/2807162/gen-zhao-wo-guo-yi-bian-shi-li-2ni-jiu-m-rvyk)

## 80. 删除有序数组中的重复项 II

模拟栈，记录出现的次数

````cpp
int removeDuplicates(vector<int>& nums) {
    int s = 0;
    int prev = INT_MAX; 
    int time = 1;
    for(int x : nums){
        if(x != prev){
            nums[s++] = x;
            prev = x;
            time = 1;
        }else{
            if(time == 1){
                time = 2;
                nums[s++] = x;
            }
        }
    }
    return s;
}
````

## 274. H 指数

这里H指数和区间长度有关，不要踩坑放回`citations[i]`

- 排序遍历
- 排序二分查找
- 桶排序

````cpp
int hIndex(vector<int>& citations) {
    ranges::sort(citations); 
    int n = citations.size();
    for(int i = n - 1; i >= 0; i--){
        if(citations[i] < (n - i)) return n - i - 1;
    }
    return n;
}

int hIndex(vector<int>& citations) {
    sort(citations.begin(), citations.end());
    int n = citations.size();
    int left = 0, right = n;
    
    while (left < right) {
        int mid = left + (right - left + 1) / 2; 
        
        if (citations[n - mid] >= mid) {
            left = mid;
        } else {
            right = mid - 1;
        }
    }
    return left;
}

int hIndex(vector<int>& citations) {
    int n = citations.size();
    vector<int> count(n + 1, 0);
    
    // 统计引用次数的频率
    for (int c : citations) {
        if (c >= n) {
            count[n]++; // 引用次数超过 n 的，都当作 n 处理
        } else {
            count[c]++;
        }
    }
    
    // 从后往前累加论文数量
    int total = 0;
    for (int i = n; i >= 0; i--) {
        total += count[i]; // 累加引用次数 >= i 的论文总数
        if (total >= i) {
            return i; // 满足条件，直接返回
        }
    }
    return 0;
}
````

[题解页](https://leetcode.cn/problems/h-index/solutions)

## 380. O(1) 时间插入、删除和获取随机元素

- 哈希+变长数组

````cpp
class RandomizedSet {
    vector<int> v;
    unordered_map<int, int> hp;
public:
    RandomizedSet() {
        srand((unsigned)time(NULL));
    }
    
    bool insert(int val) {
        if(hp.count(val)) return false;
        v.push_back(val);
        hp[val] = v.size() - 1;
        return true;
    }
    
    bool remove(int val) {
        if(!hp.count(val)) return false;
        int idx = hp[val];
        hp[v.back()] = idx;
        swap(v[idx], v.back());
        v.pop_back();
        hp.erase(val); 
        return true;
    }
    
    int getRandom() {
        int idx = rand() % v.size();
        return v[idx];
    }
};
````

## 134. 加油站

> 已经在谷底了，怎么走都是向上。

因为这里答案是唯一的

````cpp
int canCompleteCircuit(vector<int>& gas, vector<int>& cost) {
    int g = 0, min_g = 0, ans = 0; 
    for(int i = 0; i < gas.size(); i++){
        g += gas[i] - cost[i];
        if(g < min_g){
            min_g = g;
            ans = i + 1;
        }
    }
    return g >= 0 ? ans : -1;
}
````

## 135. 分发糖果

双向贪心

````cpp
int candy(vector<int>& ratings) {
    int n = ratings.size();
    int ans = n;
    vector<int> r(n, 0);
    for(int i = n - 2; i >= 0; i--){
        if(ratings[i] > ratings[i + 1]) r[i] = r[i + 1] + 1;
    }

    int l = 0;
    for(int i = 0; i < n; i++){
        if(i > 0 && ratings[i] > ratings[i - 1]) l += 1;
        else l = 0;
        ans += max(l, r[i]);
    }
    return ans;
}

int candy(vector<int>& ratings) {
    int n = ratings.size();
    int ans = n;
    vector<int> l(n, 0);
    for(int i = 1; i < n; i++){
        if(ratings[i] > ratings[i - 1]) l[i] = l[i - 1] + 1;
    }
    vector<int> r(n, 0);
    for(int i = n - 2; i >= 0; i--){
        if(ratings[i] > ratings[i + 1]) r[i] = r[i + 1] + 1;
    }

    for(int i = 0; i < n; i++){
        ans += max(l[i], r[i]);
    }
    return ans;
}
````

[灵神题解](https://leetcode.cn/problems/candy/solutions/3691236/fen-zu-xun-huan-ba-kun-nan-ti-bian-cheng-fo15)

最优做法一次遍历思路：记录上升段和峰顶以及下降段

下面是灵神代码，这里做交流学习使用

````cpp
class Solution {
public:
    int candy(vector<int>& ratings) {
        int n = ratings.size();
        int ans = n; // 先给每人分一个
        for (int i = 0; i < n; i++) {
            int start = i > 0 && ratings[i - 1] < ratings[i] ? i - 1 : i;

            // 找严格递增段
            while (i + 1 < n && ratings[i] < ratings[i + 1]) {
                i++;
            }
            int top = i; // 峰顶

            // 找严格递减段
            while (i + 1 < n && ratings[i] > ratings[i + 1]) {
                i++;
            }

            long long inc = top - start; // start 到 top 严格递增
            long long dec = i - top;     // top 到 i 严格递减
            ans += (inc * (inc - 1) + dec * (dec - 1)) / 2 + max(inc, dec);
        }
        return ans;
    }
};

// 作者：灵茶山艾府
// 链接：https://leetcode.cn/problems/candy/solutions/3691236/fen-zu-xun-huan-ba-kun-nan-ti-bian-cheng-fo15/
// 来源：力扣（LeetCode）
// 著作权归作者所有。商业转载请联系作者获得授权，非商业转载请注明出处。
````

另外一种写法

````cpp
int candy(vector<int>& ratings) {
    int n = ratings.size();

    int ans = 1;
    int up = 0;
    int down = 0;
    int peak = 0;

    for (int i = 1; i < n; ++i) {
        if (ratings[i] > ratings[i - 1]) {
            ++up;
            peak = up;
            down = 0;

            // 新增糖果数量
            ans += 1 + up;
        }
        else if (ratings[i] == ratings[i - 1]) {
            up = down = peak = 0;
            ans += 1;
        }
        else {
            up = 0;
            ++down;

            // 下降坡度的新增糖果
            ans += down;

            // 如果下降坡度超过峰值，需要给峰值额外一颗
            if (down > peak) {
                ++ans;
            }
        }
    }

    return ans;
}
````

## 13. 罗马数字转整数

当前位置的元素比下个位置的元素小，就减去当前值，否则加上当前值

````cpp
unordered_map<char, int> ROMAN = {
    {'I', 1},
    {'V', 5},
    {'X', 10},
    {'L', 50},
    {'C', 100},
    {'D', 500},
    {'M', 1000},
};

int romanToInt(string s) {
    int ans = 0;
    for (int i = 0; i + 1 < s.size(); i++) {
        int x = ROMAN[s[i]], y = ROMAN[s[i + 1]];
        ans += x < y ? -x : x;
    }
    return ans + ROMAN[s.back()];
}
````

## 12. 整数转罗马数字

贪心匹配

````cpp
string intToRoman(int num) {
    const vector<pair<int, string>> values = {
        {1000, "M"},
        {900, "CM"},
        {500, "D"},
        {400, "CD"},
        {100, "C"},
        {90, "XC"},
        {50, "L"},
        {40, "XL"},
        {10, "X"},
        {9, "IX"},
        {5, "V"},
        {4, "IV"},
        {1, "I"}
    };

    string ans;

    for (const auto& [value, symbol] : values) {
        while (num >= value) {
            ans += symbol;
            num -= value;
        }
    }

    return ans;
}
````

## 58. 最后一个单词的长度

````cpp
int lengthOfLastWord(string s) {
    int r = s.size() - 1; 
    while(r >= 0 && s[r] == ' ') r--;
    int l = r - 1;
    while(l >= 0 && s[l] != ' ') l--;
    return r - l;
}
````

## 151. 反转字符串中的单词

- 使用stack和stringstream来辅助处理
- 反向遍历然后添加到`ans`中
- 原地：先去除前后的空格，然后翻转字符串，然后翻转每个单词

````cpp
string reverseWords(string s) {
    stringstream ss(s); 
    string word;
    stack<string> st;
    while(ss >> word){
        st.push(move(word));
    }
    ostringstream oss;
    while(st.size() > 1){
        oss << move(st.top()) << ' ';
        st.pop();
    }
    oss << st.top();
    return oss.str();
}

string reverseWords(string s) {
    string ans;
    int r = s.size() - 1;
    int lb = 0;
    while(s[lb] == ' ') lb++;
    while(r >= 0){
        while(r >= 0 && s[r] == ' ') r--;
        int l = r - 1;
        while(l >= 0 && s[l] != ' ') l--;
        if(r < 0) break;
        ans += s.substr(l + 1, r - l);
        if(l != lb - 1)ans += ' ';
        r = l;
    }
    return ans;
}

void removeExtraSpaces(string& s) {
    int slow = 0;

    for (int fast = 0; fast < s.size(); ++fast) {
        if (s[fast] != ' ') {
            if (slow != 0) {
                s[slow++] = ' ';
            }

            while (fast < s.size() && s[fast] != ' ') {
                s[slow++] = s[fast++];
            }
        }
    }

    // resize 减小字符串长度的时候会去除后面的字符
    s.resize(slow);
}

string reverseWords(string s) {
    removeExtraSpaces(s);

    reverse(s.begin(), s.end());

    int start = 0;
    for (int i = 0; i <= s.size(); ++i) {
        if (i == s.size() || s[i] == ' ') {
            reverse(s.begin() + start, s.begin() + i);
            start = i + 1;
        }
    }

    return s;
}
````

## 6. Z字形变换

- 模拟
- 下标规律推导(头痛ing, debug失败)

````cpp
string convert(string s, int numRows) {
    int n = s.size();

    if (numRows == 1 || numRows >= n)
        return s;

    vector<string> rows(numRows);

    int row = 0;
    int direction = 1;

    for (char c : s) {
        rows[row] += c;

        if (row == 0)
            direction = 1;
        else if (row == numRows - 1)
            direction = -1;

        row += direction;
    }

    string ans;
    for (const string& str : rows)
        ans += str;

    return ans;
}

string convert(string s, int numRows) {
    int n = s.size();

    if (numRows == 1 || numRows >= n)
        return s;

    int cycle = 2 * numRows - 2;
    string ans;

    for (int i = 0; i < numRows; ++i) {
        for (int j = i; j < n; j += cycle) {
            // 竖直方向的字符
            ans += s[j];

            // 斜向的字符
            int diagonal = j + cycle - 2 * i;

            if (i != 0 && i != numRows - 1 && diagonal < n) {
                ans += s[diagonal];
            }
        }
    }

    return ans;
}
````

## 28. 找出字符串中第一个匹配项的下标

- 暴力匹配
- KMP算法

````cpp
// 调用库函数
int strStr(string haystack, string needle) {
    return haystack.find(needle);
}
````

## 392. 判断子序列

````cpp
bool isSubsequence(string s, string t) {
    int l = 0; 
    for(int i = 0; i < t.size(); i++){
        if(l == s.size()) return true;
        if(s[l] == t[i]) l++;
    }
    return l == s.size();
}
````

## 167. 两数之和 II - 输入有序数组

- 二分
- 双指针

````cpp
vector<int> twoSum(vector<int>& numbers, int target) {
    for(int i = 0; i < numbers.size(); i++){
        int idx = upper_bound(numbers.begin(), numbers.end(),
                            target - numbers[i]) - numbers.begin() - 1;
        if(idx < numbers.size() && numbers[idx] == target - numbers[i]) 
            return {i + 1, idx + 1};
    } 
    return {1, 2};
}

vector<int> twoSum(vector<int>& numbers, int target) {
    int l = 0, r = numbers.size() - 1;
    while(l < r){
        int sum = numbers[l] + numbers[r];
        if(sum == target) return {l + 1, r + 1};
        else if(sum < target) l++;
        else r--;
    }
    return {1, 2};
}
````

## 209. 长度最小的子数组

- 不定长滑动窗口(O(n))
- 前缀和 + 二分(n log(n))

````cpp
int minSubArrayLen(int target, vector<int>& nums) {
    int ans = INT_MAX; 
    int l = 0;
    int sum = 0;
    for(int r = 0; r < nums.size(); r++){
        sum += nums[r];
        if(sum < target) continue;
        
        while(sum >= target)
        {
            sum -= nums[l];
            l++;
        }
        ans = min(ans, r - l + 2);
    }
    return ans == INT_MAX ? 0 : ans;
}
````

## 3. 无重复字符的最长子串

不定长滑动窗口

````cpp
int lengthOfLongestSubstring(string s) {
    int cnt[256] = {0};
    int ans = 0, l = 0;
    for(int r = 0; r < s.size(); ++r){
        cnt[s[r]]++; 
        if(cnt[s[r]] == 2)
        {
            while(s[l] != s[r])
            {
                cnt[s[l]]--;
                l++;
            }
            cnt[s[l]]--;
            l++;
        }
        ans = max(ans, r - l + 1);
    }
    return ans;
}
````

## 120. 三角形最小路径和

````cpp
int minimumTotal(vector<vector<int>>& triangle) {
    int n = triangle.size();
    vector<vector<int>> dp(n);
    for(int i = 0; i < n; i++)
        dp[i] = vector<int>(i + 1, 0);

    dp[0][0] = triangle[0][0];
    for(int i = 1; i < n; i++){
        dp[i][0] = dp[i - 1][0] + triangle[i][0];
        dp[i][i] = dp[i - 1][i - 1] + triangle[i][i];
        for(int j = 1; j < i; j++){
            dp[i][j] = triangle[i][j] + min(dp[i - 1][j], dp[i - 1][j - 1]);
        }
    }

    int ans = INT_MAX;
    for(int i = 0; i < n; i++){
        ans = min(ans, dp[n - 1][i]);
    }
    return ans;
}
````

空间优化：

````cpp
int minimumTotal(vector<vector<int>>& triangle) {
    int n = triangle.size();
    vector<int> f = triangle[n - 1]; 
    
    for (int i = n - 2; i >= 0; i--) {
        for (int j = 0; j <= i; j++) {
            f[j] = min(f[j], f[j + 1]) + triangle[i][j];
        }
    }
    return f[0];
}
````
