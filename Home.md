# Unit Testing Neetcode solution no. 25
# Search in Rotated search array
## Problem
![Screenshot 2023-07-01 020039](https://github.com/abhinnaya5/UnitTestSolution/assets/95295376/1dd1fe18-5338-44e4-bd63-ffaf9c55a0b5)
![Screenshot 2023-07-01 020204](https://github.com/abhinnaya5/UnitTestSolution/assets/95295376/adc9d46a-c348-43d2-9e12-ed32e635207c)

![Screenshot 2023-07-01 020240](https://github.com/abhinnaya5/UnitTestSolution/assets/95295376/d5cf0a67-2bc0-4fe0-a2c4-041de0080452)

## Solution
### intuition :
The given problem asks us to find the index of the target element in the given rotated sorted array.

### Approach : 


* The Binary search approach is based on the fact that a rotated sorted array can be divided into two sorted arrays.


1. The approach starts with finding the mid element and compares it with the target element.
2. If they are equal, it returns the mid index. If the left half of the array is sorted, then it checks if the target lies between the start and the mid, and updates the end pointer accordingly.
3. Otherwise, it checks if the target lies between mid and end, and updates the start pointer accordingly.
4. If the right half of the array is sorted, then it checks if the target lies between mid and end, and updates the start pointer accordingly.
5. Otherwise, it checks if the target lies between start and mid, and updates the end pointer accordingly.
6. This process continues until the target element is found, or the start pointer becomes greater than the end pointer, in which case it returns -1.
7. This approach has a time complexity of O(log n).


### Complexity : 



   *  Time Complexity:
        1. The time complexity of the Brute force approach is O(n), where n is the size of the input array.
        2. The time complexity of the Binary search approach is O(log n), where n is the size of the input array.

   *  Space Complexity:
    The space complexity of both approaches is O(1) as we are not using any extra space to store any intermediate results.



### Code

```
class Solution {
public:
    int search(vector<int>& nums, int target) {
        int left = 0;
        int right = nums.size() - 1;

        while (left <= right) {
            int mid = left + (right - left) / 2;

            if (nums[mid] == target) {
                return mid;
            }

            // If the left half is sorted
            if (nums[left] <= nums[mid]) {
                // Check if the target lies within the left half
                if (target >= nums[left] && target < nums[mid]) {
                    right = mid - 1;
                }
                else {
                    left = mid + 1;
                }
            }
            // If the right half is sorted
            else {
                // Check if the target lies within the right half
                if (target > nums[mid] && target <= nums[right]) {
                    left = mid + 1;
                }
                else {
                    right = mid - 1;
                }
            }
        }

        return -1;  // Target element not found
    }
};
```

##  Unit Test

only one unit test that can be done since the code are so short.
i use the google test framework in my visual studio to test it.

* Result of test

![Screenshot 2023-07-01 034432](https://github.com/abhinnaya5/UnitTestSolution/assets/95295376/5417ecef-b56c-4408-ba62-dd96ca93afd3)

* Explanation

here i use to test if the input arrays and the desired target is correct, then the result will be satisfied, and it successfully passed
```
#include "pch.h"
#include "C:\Users\User\source\repos\Neetcode25_Solution\Solution.cpp"

TEST(SearchTest, FindTargetInRotatedArray) {
    std::vector<int> nums = { 4, 5, 6, 7, 0, 1, 2 };
    int target = 0;

    int result = search(nums, target);

    EXPECT_EQ(result, 4);
}
```
so in this unit test code, i link a reference to my solution code by including the path to the code directory, and then i make a test
of the search to find the target rotated array


## UI Test binary search rotated array

so in here i add an html file to the solution_ui code, to display the simple ui to this code

```
<!DOCTYPE html>
<html>
<head>
    <title>Search UI Test</title>
    <style>
        .container {
            width: 400px;
            margin: 0 auto;
        }

        .input-group {
            margin-bottom: 10px;
        }

        .result {
            font-weight: bold;
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>Search UI Test</h1>
        <div class="input-group">
            <label for="nums">Array:</label>
            <input type="text" id="nums" value="4, 5, 6, 7, 0, 1, 2">
        </div>
        <div class="input-group">
            <label for="target">Target:</label>
            <input type="text" id="target" value="0">
        </div>
        <button onclick="runTest()">Run Test</button>
        <div class="result" id="result"></div>
    </div>

    <script>
        function search(nums, target) {
            // Convert the string input to an array of numbers
            nums = nums.split(',').map(Number);

            let left = 0;
            let right = nums.length - 1;

            while (left <= right) {
                let mid = left + Math.floor((right - left) / 2);

                if (nums[mid] === target) {
                    return mid;
                }

                // If the left half is sorted
                if (nums[left] <= nums[mid]) {
                    // Check if the target lies within the left half
                    if (target >= nums[left] && target < nums[mid]) {
                        right = mid - 1;
                    }
                    else {
                        left = mid + 1;
                    }
                }
                // If the right half is sorted
                else {
                    // Check if the target lies within the right half
                    if (target > nums[mid] && target <= nums[right]) {
                        left = mid + 1;
                    }
                    else {
                        right = mid - 1;
                    }
                }
            }

            return -1;  // Target element not found
        }

        function runTest() {
            const numsInput = document.getElementById('nums');
            const targetInput = document.getElementById('target');
            const resultDiv = document.getElementById('result');

            const nums = numsInput.value.trim();
            const target = parseInt(targetInput.value);

            const result = search(nums, target);

            resultDiv.textContent = `Target index: ${result}`;
        }
    </script>
</body>
</html>
```

## Screenshot for the UI

![Screenshot 2023-07-01 140407](https://github.com/abhinnaya5/UnitTestSolution/assets/95295376/c892969d-bb43-4a9b-9861-3432e4c85c73)

![Screenshot 2023-07-01 140423](https://github.com/abhinnaya5/UnitTestSolution/assets/95295376/e59300da-22bd-48ce-abfb-29db97f12581)

![Screenshot 2023-07-01 140444](https://github.com/abhinnaya5/UnitTestSolution/assets/95295376/1c5eeb41-cfc7-4e07-8485-04a153c51ca9)

* i test everything from the example from the question, and the result showed that its correct

