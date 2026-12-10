# Other

这里主要记录一些学到了新东西的题目

## 2256. 最小平均差

每日一题，前后缀和可以通过`sum - prefixSum`得到

cpp中`accumulate`是顺序求和，`reduce`支持多核，但需要支持“结合律”和“交换律”

````cpp
// 自己写的原版
int minimumAverageDifference(vector<int>& nums) {
    int n = nums.size(); 
    vector<long> post(n, 0);
    for(int i = n - 2; i >= 0; i--)
        post[i] = post[i + 1] + nums[i + 1];

    long cur = INT_MAX, pre = 0;
    int ans = 0;
    for(int i = 0; i < n - 1; i++){
        pre += nums[i];
        long temp = abs(pre / (i + 1) - post[i] / (n - 1 - i));
        if(temp < cur)
        {
            cur = temp;
            ans = i;
        }
    }

    pre += nums[n - 1];
    long temp = abs(pre / n);
    if(temp < cur)
    {
        cur = temp;
        ans = n - 1;
    }
    return ans;
}

// 改进版
int minimumAverageDifference(vector<int>& nums) {
    int n = nums.size(); 
    long sum = reduce(nums.begin(), nums.end(), 0L);

    long cur = INT_MAX, pre = 0;
    int ans = 0;
    for(int i = 0; i < n - 1; i++){
        pre += nums[i];
        long temp = abs(pre / (i + 1) - (sum - pre) / (n - 1 - i));
        if(temp < cur)
        {
            cur = temp;
            ans = i;
        }
    }

    long temp = sum / n;
    if(temp < cur)
    {
        cur = temp;
        ans = n - 1;
    }
    return ans;
}
````

[题解页](https://leetcode.cn/problems/minimum-average-difference/solutions)

## 2090. 半径为K的子数组

扩展无需后缀数组，计算的时候只需要更新中心点的值就行了

````cpp
vector<int> getAverages(vector<int> &nums, int k)
{
    int n = nums.size(), l = 0;
    long cur = 0;
    vector<int> ans(n, -1);
    if (k > n)
        return ans;

    vector<long> post(n + 1, 0);
    for (int i = n - 1; i >= 0; i--)
    {
        post[i] = post[i + 1] + nums[i];
    }

    for (int i = 0; i < n; i++)
    {
        cur += nums[i];
        if (i + k >= n)
            break;
        if (i - l < k)
            continue;

        ans[i] = (cur + post[i + 1] - post[i + k + 1]) / (2 * k + 1);
        cur -= nums[l++];
    }
    return ans;
}

vector<int> getAverages(vector<int> &nums, int k)
{
    int n = nums.size(), l = 0;
    long cur = 0;
    vector<int> ans(n, -1);
    if (k > n)
        return ans;

    for (int i = 0; i < n; i++)
    {
        cur += nums[i];
        if (i - l + 1 < (2 * k + 1))
            continue;

        int mid = i - k;
        ans[mid] = cur / (2 * k + 1);
        cur -= nums[l++];
    }
    return ans;
}
````

## 3439. 重新安排会议得到最多空余时间 I

这里的难点在于如何以O(1)空间计算区间之间的间隔

````cpp
int maxFreeTime(int eventTime, int k, vector<int>& startTime, vector<int>& endTime) {
    int n = startTime.size();

    vector<int> record(n + 1);
    record[0] = startTime[0] - 0;
    for (int i = 1; i < n; i++)
    {
        record[i] = startTime[i] - endTime[i - 1];
    }
    record[n] = eventTime - endTime[n - 1];
    
    int ans = 0;
    int cur = 0;
    for (int i = 0; i <= n; i++)
    {
        cur += record[i];

        int left = i - k;
        if(left < 0) continue;

        ans = max(cur ,ans);
        cur -= record[left];
    }
    return ans; 
}

int maxFreeTime(int eventTime, int k, vector<int>& startTime, vector<int>& endTime) {
    int n = startTime.size();

    auto get = [&](int i){
        if(i == 0) return startTime[0];
        else if(i == n) return eventTime - endTime[n - 1];
        else return startTime[i] - endTime[i - 1];
    };
    int ans = 0, cur = 0, l = 0;
    for (int i = 0; i <= n; i++)
    {
        cur += get(i);

        if(i - l + 1 < k + 1) continue;

        ans = max(cur ,ans);
        
        cur -= get(l++);
    }
    return ans; 
}
````
