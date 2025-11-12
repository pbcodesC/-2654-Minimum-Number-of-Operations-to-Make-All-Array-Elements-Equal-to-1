# -2654-Minimum-Number-of-Operations-to-Make-All-Array-Elements-Equal-to-1
class Solution {
public:
    int minOperations(vector<int>& nums) {
        int n = nums.size();
        int ones = count(nums.begin(), nums.end(), 1);

        // Case 1: already have some 1s
        if (ones > 0) {
            return n - ones;
        }

        // Case 2: no 1s, find shortest subarray with gcd = 1
        int minLen = INT_MAX;

        for (int i = 0; i < n; ++i) {
            int g = nums[i];
            for (int j = i + 1; j < n; ++j) {
                g = gcd(g, nums[j]);
                if (g == 1) {
                    minLen = min(minLen, j - i + 1);
                    break;  // no need to check further for this i
                }
            }
        }

        if (minLen == INT_MAX) {
            // no subarray found with gcd = 1
            return -1;
        }

        // (minLen - 1) ops to make first 1 + (n - 1) to make all 1s
        return (minLen - 1) + (n - 1);
    }
};
