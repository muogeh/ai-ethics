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

## .Take the string input Convert it to lowercase Remove spaces and punctuation.Reverse the cleaned string Compare original cleaned string with reversed string If they are equal → it is a palindrome Else → it is not a palindrome.

# 2.Implement your solution in Python
""
def is_palindrome(text):
    # Convert to lowercase
    text = text.lower()
    
    # Remove non-alphanumeric characters
    cleaned_text = ""
    
    for char in text:
        if char.isalnum():  # Keep only letters and numbers
            cleaned_text += char
    
    # Reverse cleaned text
    reversed_text = cleaned_text[::-1]
    
    # Compare
    return cleaned_text == reversed_text

# 3.Test with examples: racecar, hello, A man a plan a canal Panama
print(is_palindrome("racecar"))  # True
print(is_palindrome("hello"))    # False
print(is_palindrome("A man a plan a canal Panama"))  # True

# 4.Debug any issues yourself
## My function returned incorrect results because I forgot to move the left and right pointers inside the loop.This caused an infinite loop.I fixed it by adding left += 1 and right -= 1 after each comparison.

# Step 2: Strategic AI use After you have a working solution, ask AI:
# "I wrote a function to check palindromes. Here's my approach: [paste YOUR code]

def is_palindrome(text):
    # Convert to lowercase
    text = text.lower()
    
    # Remove non-alphanumeric characters
    cleaned_text = ""
    
    for char in text:
        if char.isalnum():  # Keep only letters and numbers
            cleaned_text += char
    
    # Reverse cleaned text
    reversed_text = cleaned_text[::-1]
    
    # Compare
    return cleaned_text == reversed_text


# 1.What's the time complexity?
## The time goes through every character once → O(n)

# 2.What edge cases am I missing?
##  Empty string,only punctuation,single character numbers and emojis

# 3.Alternatives and trade-offs?
## List + join,Two-pointer,One-liner Pythonic and Recursion

# 4.How does it perform on very long strings?"
## On a very long strings, my current implementation may become slow because string concatenation inside the loop repeatedly copies the string, which can lead to O(n²) time complexity. Additionally, it creates extra memory usage by storing both the cleaned string and its reversed version. For very large inputs, a list-based approach or a two-pointer method would be more efficient.

# Step 3: Reflection
# What did you learn by struggling first?
## By trying to solve it myself first, I learned how palindrome logic actually works.I understood how to compare characters from both ends of a string and why cleaning the input removing spaces and punctuations. 

# How is your understanding different than if you'd just asked for the solution?
## If I had asked for the solution immediately, I would probably understand what the code does, but not why it works. By struggling first, I had to think about the steps myself. Now I understand the reasoning behind each line of code, not just the syntax.

# Can you now implement similar functions (reverse a string, find duplicates) without AI?
## I feel more confident now. Since I understand how string indexing and loops work, I can write a function to reverse a string or check for duplicates using similar logic.I might still need some help for more complex problems, but I can now solve basic string problems on my own.

# What mental model did you build?
## I built the mental model that a palindrome works by checking symmetry — comparing characters from the outside moving inward. I also learned that before solving a problem, I should think about cleaning or preparing the input first. Now I try to break problems into small logical steps instead of looking for a shortcut.

#  Part C: Testing Your Understanding

#  Without using AI, complete these variations:
## 1.Ignore spaces and punctuation
## 2.Make it case-insensitive
## 3.Return the position where the string stops being a palindrome (if not a palindrome)
## Then use AI strategically: "I modified my palindrome function to handle these cases

def check_palindrome_pythonic(text):
    # Clean text: lowercase + keep only letters and numbers
    cleaned = "".join(char.lower() for char in text if char.isalnum())
    
    # Two-pointer comparison to find mismatch
    left = 0
    right = len(cleaned) - 1
    
    while left < right:
        if cleaned[left] != cleaned[right]:
            return f"Not a palindrome. Mismatch at positions {left} and {right}"
        left += 1
        right -= 1
    
    return "It is a palindrome"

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
| Systems thinking             | _/3   | To know how backend and frontend interact with database|
| Critical evaluation          | _/3   | Asking the right why questions about every problems    |
| Debugging mindset            | _/3   | Reading error codes and carefully debugging codes      |
| Conceptual understanding[why]| _/2   | Understand problem and knowing the right tool to use   |

# Action plan: 3 specific actions this week to improve it without outsourcing thinking to AI.

## I will practice how to write codes myself without copying it directly
## Understanding and explaining concept my own way for better study
## Reading and understanding line of codes for error messages.
