# Add-two-numbers
class Solution(object):     def addTwoNumbers(self, l1, l2):      c=0;h=ListNode();p=h      while l1 or l2 or c:       s=c+(l1.val if l1 else 0)+(l2.val if l2 else 0)       c=s//10;p.next=ListNode(s%10);p=p.next       l1=l1.next if l1 else None       l2=l2.next if l2 else None      return h.next
