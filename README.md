# 11.-Container-With-Most-Water

You are given an integer array height of length n. There are n vertical lines drawn such that the two endpoints of the ith line are (i, 0) and (i, height[i]).
Find two lines that together with the x-axis form a container, such that the container contains the most water.
Return the maximum amount of water a container can store.
Notice that you may not slant the container.

class Solution(object):
    def maxArea(self, height):
        """
        :type height: List[int]
        :rtype: int
        """
        m = 0
        l = 0
        r = len(height) - 1
        
        while l != r:
            a = min(height[l], height[r]) * (r - l)  # checking the area of water trapped
            if a > m:  # upgrading the max value here
                m = a
            
            if height[l] < height[r]:  # we'll always increase the index of shorter height one
                l += 1
            else:
                r -= 1
                
        return m  # return the max area we got!

