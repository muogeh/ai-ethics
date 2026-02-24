# Part A: The Critical Distinction

# 1.Write down your honest answers:

# * How have you used AI for coding so far?
## I've used AI as a learning guide to be able to generate codes and debugg codes.

# * Do you ask AI for solutions before trying yourself?
## Certainly,coding is my passion as such,when am faced with problem,i pour all my energy and to profer solution to it without AI's assistance.

# * Can you explain code you've submitted without AI's help?
## Codes submitted by me can be explain without AI's help based on the fact that i have learned how to code so the code explaination will be much easier.

# * What would happen if AI was suddenly unavailable during an exam or interview?
## AI is only a tool to aid learning,so without AI,i can be able to face any interview or exam based on what i've learned so far.

# 2.Identify your current pattern: Which learner are you now?
##  My pattern of learner is Learner B because; "AI is my learning amplifier" Attempts the problem first Asks: "Why does this approach work? What are the trade-offs?" Tests understanding by explaining concepts and Uses AI to explore deeper, not to avoid thinking.

# 3. Write a brief paragraph: Where are you now, and where do you want to be?
##  At the moment as a beginner,i uses AI as a tool to amplify my learning but in future i want to be thinking for people by solving problems and creating new innovation with AI.


#   Part B: The Wrong Way vs. The Right Way

#  Track B — The Right Way (DO THIS): 
#  Step 1: Attempt independently

# 1.Write pseudocode for a palindrome check

## .FUNCTION IsPalindromeNumber(n)
        CONVERT n TO string → numStr
        REVERSE numStr → reversedStr

        IF numStr EQUALS reversedStr THEN
            RETURN True
        ELSE
            RETURN False
        END IF
    END FUNCTION.

# 2.Implement your solution in Python
""
def check_palindrome(s):
    
    # Remove spaces, punctuation, and make everything lowercase
    cleaned = ''.join(c.lower() for c in s if c.isalnum())
    
    # Check if the cleaned string reads the same forward and backward
    return cleaned == cleaned[::-1]

""

# 3.Test with examples: racecar, hello, A man a plan a canal Panama
print(check_palindrome("racecar"))  
print(check_palindrome("hello"))    
print(check_palindrome("A man a plan a canal Panama"))

# 4.Debug any issues yourself
## My function caused an infinite loop because i forgot to update the left and right pointers inside the while loop. Since the pointer never changed,the loop condition always stayed true.I fixed the problem by adding left += 1 and right -= 1 after each comparison so the pointers move forward the center of the string.

# Step 2: Strategic AI use After you have a working solution, ask AI:
# "I wrote a function to check palindromes. Here's my approach: [paste YOUR code]

def check_palindrome(s):
    
    # Remove spaces, punctuation, and make everything lowercase
    cleaned = ''.join(c.lower() for c in s if c.isalnum())
    
    # Check if the cleaned string reads the same forward and backward
    return cleaned == cleaned[::-1]

# 1.What's the time complexity?
## The time complexity is O(n) which is linear time (n=length of the string) it scans the strings few times.

# 2.What edge cases am I missing?
##  Empty string,string with punctuation,unicode characters, very long string.

# 3.Alternatives and trade-offs?
## Uses less memory, slightly more complex to write and same time complexity O(n)

# 4.How does it perform on very long strings?"
## On a very long strings, my current implementation may become slow because string concatenation inside the loop repeatedly copies the string, which can lead to O(n²) time complexity. Additionally, it creates extra memory usage by storing both the cleaned string and its reversed version. For very large inputs, a list-based approach or a two-pointer method would be more efficient.

# Step 3: Reflection
# What did you learn by struggling first?
## By trying to solve it myself first, I learned problem solving how palindrome logic actually works.I understood how to compare characters from both ends of a string and why cleaning the input removing spaces ,punctuations and time complexity.

# How is your understanding different than if you'd just asked for the solution?
## If I had asked for the solution immediately, I would probably understand what the code does, but not why it works. By struggling first, I had to think about the steps myself. Now I understand the reasoning behind each line of code, not just the syntax.

# Can you now implement similar functions (reverse a string, find duplicates) without AI?
## I feel more confident now. Since I understand how string indexing and loops work, I can write a function to reverse a string or check for duplicates using similar logic.I might still need some help for more complex problems, but I can now solve basic string problems on my own.

# What mental model did you build?
## I built the mental model of string reversal model for checking how a palindrome works by comparing string and its reversal.

#  Part C: Testing Your Understanding

#  Without using AI, complete these variations:
## 1.Ignore spaces and punctuation
## 2.Make it case-insensitive
## 3.Return the position where the string stops being a palindrome (if not a palindrome)
## Then use AI strategically: "I modified my palindrome function to handle these cases

### AI prompted ###
def check_palindrome(s):
    # Remove spaces, punctuation, and make everything lowercase
    cleaned = ''.join(c.lower() for c in s if c.isalnum())
    
    # Compare cleaned string with its reverse, and return position if not a palindrome
    left, right = 0, len(cleaned) - 1
    
    while left < right:
        if cleaned[left] != cleaned[right]:
            return f"Not a palindrome. Mismatch at position {left} and {right}."
        left += 1
        right -= 1
    
    return True

# Did I miss any edge cases? How could I make this more efficient?"
## Empty string: '' '',string with only space / punctuation: ''!!!'' or '' '',Unicode characters and Emojis

#   Part D: The Fairness Contract

# 1.I will use AI when:

## * After I've attempted a problem for at least 20 minutes
## * To understand why my solution works/doesn't
## * To explore alternatives after I have a working solution
#  [add your rules]
## * I can be able write understand and explain my codes.
## * when there is the need for new discoveries for the benefit of humanity
## * I want to standout while solving critical problem.
## * when i need a platform to showcase my creativity

# 2.I will NOT use AI when:

## * I haven't tried the problem myself
## * I'm taking an assessment or test
## * I need to build fundamentals
# [add your rules]
## * Am still learning to code and debugg my codes
## * I dont know or have solution to a problem
## * When i can not think objectively or critically

# 3.    I know I'm using AI fairly when:

## * I can explain my code without looking at AI's response
## * I could solve similar problems without AI
## * I feel more confident in my abilities

#   [add your rules]
## * when i understands a problem and can profer solution to it
## * When i want to do research that is beneficial to the world
## * When i want collaboration to be able to run a big project

  musa ogeh 20/2/2026 
## Sign and date this contract.

# Part E: Real-World Scenario Analysis

# * Interview: "Explain how you'd implement a caching system." If you always relied on AI can you answer?
## It will be difficult to answer and explain how the implementation of the concept of caching system works if you always relied on AI for answers during interview. 
# * Production bug at 2 AM: AI is unavailable. Can you debug code you don't fully understand?
## If there is a production bug at 2am without AI i will improvise through trying and error,carefully reading and understanding what the code does and carefully debuging and fixing the codes step by step. 
# * New tech with little documentation: If you never learned to read docs and experiment, what happens?
## You will get stuck and not develop real problem solving skills,which probaby might lead to loss of opportunities.On the contrary, if you carefully read documentation, think logically and fixes problem through trial and error the better.

# * Write a paragraph: How does using AI fairly now prepare you for these scenarios?
## * When you attempt problems yourself first and then use AI to review or improve your work, you strengthen your understanding. This approach helps you stay confident and capable during interviews, emergencies, or when learning something new.


#  Part F: Building Irreplaceable Skills

# Rate yourself 1–5 and write an improvement plan for your lowest area:

| Problem decomposition        | Rating| Improvement Plan                                       |
|------------------------------|-------|--------------------------------------------------------|
| Systems thinking             | 2/5   | To know how backend and frontend interact with database|
| Critical evaluation          | 2/5   | Asking the right why questions about every problems    |
| Debugging mindset            | 2/5   | Reading error codes and carefully debugging codes      |
| Conceptual understanding[why]| 1/5   | Understand problem and knowing the right tool to use   |

# Action plan: 3 specific actions this week to improve it without outsourcing thinking to AI.

## I will write more codes this week to fully understand some learnt concept
## I will study more documentation this week on the python.org website
## I will perform more debugging this week by building some simple projects
