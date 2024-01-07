Welcome to the Franks-Repository wiki!
#########################
###### Exercise 1  ######
#########################
### Character Input
### Create a program that asks the user to enter their name and their age.
# name = input("What is your name? ")
# age  = int(input("How old are you? "))
# y100 = 2024+age
# print("You entered: " + name + ", and you stated that your are " + str(age) + " years old. If that is correct, you will be 100 years in " + str(y100) + ".")  

#########################
###### Exercise 2  ######
#########################
### Odd og Even
#num1 = int(input("Please enter a number to check. "))
#num2 = int(input("Please enter a number to divide by. "))
 #if num1 % 4 == 0:
 #    print(num1, "You picked an even number which is a multiple of 4") 
 #elif num1 % 2 == 0:
 #    print(num1, "You picked an even number which is not a multiple of 4") 
 #else: 
 #    print("You picked an odd number.")
 #if num1 % num2 == 0:
 #    print(num1, "divedes evenly by ", num2)
 #else:
 #    print(num1, "does not divide evenly by ", num2)



#########################
###### Exercise 3  ######
#########################
###  List less than ten
# a = [1, 1, 2, 3, 5, 8, 13, 21, 34, 55, 89]
# for element in a:
#   print(element)

#my_list = [1, 3, "Frank", [5, 6, 7]]
#for element in my_list:
#    print(element)

#a = [1, 1, 2, 3, 5, 8, 13, 21, 34, 55, 89]
#b = []
#for element in a:
#    if element >5: print(element)
        
#a = [1, 1, 2, 3, 5, 8, 13, 21, 34, 55, 89]
#b = []
#for element in a:
#    if element >5: 
#        b.append(element)
#    b.sort() # Sort list
#print("Dette er den nye liste: ",  b)
#print()
        
#numbers = [7,3,13,6,8,5,1,2,4,15,9,10,12,14,11]
#lessFnums = []
#lessNnums = []
##Instead of printing the elements one by one, make a new list that has all the elements less than 5 from this list in it and print out this new list.
#for num in numbers:
#    if num < 5: #Compare numbers in list against 5
#        lessFnums.append(num) #Add numbers that are less than 5 to our list
#        lessFnums.sort() # Sort list
##Print the List
#print(lessFnums)
#print()



#########################
###### Exercise 4  ######
#########################
### Create a program that asks the user for a number and then print out a list of all the divisors of that number. 
### For example, 13 is a divisor of 26 because 26 / 13 has no remainder.)

# divisors = []
# number_in = int(input ("Enter a number: "))
# max_divisor = int((number_in/2))
# print("You entered: ", number_in)
# numbers_to_check = range(1, max_divisor+1, 1)
# # Pseudo code
# # For all hole numbers in the range 1 to max_divisor + the number itself, check if modulus() equals 0. If true then append the number to the list name divisors.
# for x in numbers_to_check:
#     if number_in % x == 0:
#        divisors.append(x)
# divisors.append(number_in)
# print("List of divisors for", number_in, "are: ", divisors)       

# Solution given:
# num = int(input("Please choose a number to divide: "))
# listRange = list(range(1,num+1))
# divisorList = []
# for number in listRange:
#     if num % number == 0:
#         divisorList.append(number)
# print(divisorList)

#########################
###### Exercise 5  ######
#########################
# Take two lists, say for example these two:
#  a = [1, 1, 2, 3, 5, 8, 13, 21, 34, 55, 89]
#  b = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13]
#  and write a program that returns a list that contains only the elements that are common between the lists (without duplicates). 
# Make sure your program works on two lists of different sizes.
# import random
# list1 = [random.randrange(1,100) for i in range(0,10)]  # List with 10 random numbers in the range 0 to 100
# list2 = [random.randrange(1,100) for i in range(0,15)]  # List with 15 random numbers in the range 0 to 100
# list3 = []                                              # List to hold common elements from list1 and list2.
# list1.sort()  # Sort the numbers in the list
# list2.sort()  # Sort the numbers in the list
# print(list1)
# print(list2)
# #Pseudo Code:  Take 1 element a time from the first list and check if it exist in the second list. If true, append the value to list3.
# for x in list1:
#     if x in list2: 
#         list3.append(x)
# print(list3)        
# ## OneLiner: list(set(list1).intersection(set(list2)))

#########################
###### Exercise 6  ######
#########################
# Ask the user for a string and print out whether this string is a palindrome or not. (A palindrome is a string that reads the same forwards and backwards.)
# string_entered = str(input("Enter a string:"))
# print(string_entered)
# reversed_string=string_entered[::-1]
# print(reversed_string)
# if string_entered == reversed_string:
#    print("The string entered is a palindrome")
# else:
#    print("The string entered is not a palindrome")

#########################
###### Exercise 7  ######
#########################
# Let’s say I give you a list saved in a variable: a = [1, 4, 9, 16, 25, 36, 49, 64, 81, 100]. 
# Write one line of Python that takes this list a and makes a new list that has only the even elements of this list in it.
# list1 = [1,2,3,4,5,8,7,8,9,10]
# list1 = [-34, 0, 1, 4, 9, 16, 25, 36, 49, 64, 81, 100]
# list2 = []
# for x in list1:
#     if x == 0:
#         list2.append(x)
#     elif x % 2 == 0:
#         list2.append(x)
# print(list2)        
##############################################
# Solution #
##############################################
# a = [-33, -34, 0, 1, 4, 9, 16, 25, 36, 49, 64, 81, 100]
# b = [number for number in a if number % 2 == 0]
# print(b)

#########################
###### Exercise 8  ######
#########################
# Make a two-player Rock-Paper-Scissors game. 
# (Hint: Ask for player plays (using input), compare them, print out a message of congratulations to the winner, and ask if the players want to start a new game)
# player1_choise = input("Player 1, Enter (R)ock, (P)aper, (S)cissors or (Q)uit: ")
# player2_choise = input("Player 2, Enter (R)ock, (P)aper, (S)cissors or (Q)uit: ")
# if player1_choise == player2_choise:
#     print("Tie")
# elif player1_choise == "R" and player2_choise == "P": print("Player 2 wins")
# elif player1_choise == "R" and player2_choise == "S": print("Player 1 wins")
# elif player1_choise == "P" and player2_choise == "R": print("Player 1 wins")
# elif player1_choise == "P" and player2_choise == "S": print("Player 2 wins")
# elif player1_choise == "S" and player2_choise == "R": print("Player 2 wins")
# elif player1_choise == "S" and player2_choise == "P": print("Player 1 wins")

#########################
###### Exercise 9  ######
#########################    
# Generate a random number between 1 and 9 (including 1 and 9). 
# Ask the user to guess the number, then tell them whether they guessed too low, too high, or exactly right.
# Extras:
# Keep the game going until the user types “exit”
# Keep track of how many guesses the user has taken, and when the game ends, print this out.
# #################################################################################################
#                                    Solution to first task                                       #
# #################################################################################################
# import random
# random_number = random.randint(1,9)
# print()
# print("Type 0 to exit")
# user_guess = int(input("Guess a number between 1 and 9 both included:"))
# if   user_guess == 0: exit
# elif user_guess < random_number: print("To Low")
# elif user_guess > random_number: print("To High")
# elif user_guess == random_number: print("You guessed right")
#
# #################################################################################################
#                                    Solution to extras                                           #
# #################################################################################################
# import random

# random_number = random.randint(1,9)
# number_of_guesses = 0
# user_guess = 10


# while user_guess != random_number and user_guess != 0:
#     user_guess = int(input("Guess a number between 1 and 9 both included:"))
    
#     if   user_guess == 0: 
#          break
#     number_of_guesses += 1

#     if user_guess < random_number: 
#              print("To Low")
#     elif user_guess > random_number: 
#              print("To High")
#     else:
#              print("Right on")
#              print("You used", number_of_guesses, "guesses")


#########################
#####  Exercise 10  #####
#########################
# Take two lists, say for example these two:
#	a = [1, 1, 2, 3, 5, 8, 13, 21, 34, 55, 89]
#	b = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13]
# and write a program that returns a list that contains only the elements that are common between the lists (without duplicates). 
# Make sure your program works on two lists of different sizes. Write this in one line of Python using at least one list comprehension. 
# (Hint: Remember list comprehensions from Exercise 7).
# a = [1, 1, 2, 3, 5, 8, 13, 21, 34, 55, 89]
# b = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13]
# result = []
# result_overlap = [i for i in set(a) if i in b]
# print("List a: ", a)
# print("List b: ", b)
# print("List result: ", result)
# print("List result_overlap: ", result_overlap)
# for element in result_overlap:
#     if element not in result:
#         result.append(element)
# print("List result: ", result)


#########################
#####  Exercise 11  #####
#########################
# Ask the user for a number and determine whether the number is prime or not. (For those who have forgotten, a prime number is a number that has no divisors.).
# See exercise 4

# def is_prime(num):
#     if num <= 1:
#         return False
#     for i in range(2, int(num**0.5) + 1):
#         print("num = ", num)
#         print(int(num**0.5) + 1)
#         print("i =", i)
#         print("num % i =", num % i)
#         if num % i == 0:
#             return False
#     return True

# # Get user input
# user_input = int(input("Enter a number: "))

# # Check if the entered number is prime
# if is_prime(user_input):                            # Call to the function is_prime defined above.
#     print(user_input, "is a prime number.")
# else:
#     print(f"{user_input} is not a prime number.")

#########################
#####  Exercise 12  #####
#########################
# Write a program that takes a list of numbers (for example, a = [5, 10, 15, 20, 25]) and makes a new list of only the first and last elements of the given list. 
# For practice, write this code inside a function.
# a = [5, 10, 15, 20, 25]
# b = []
# print("Lengt of list =", len(a))
# print("First element of list: ", a[0])
# print("Last element in list: ", a[len(a)-1])   # a[-1]  also give the last element in the list.
# #print("Last element in list: ", a[-1])
# b.append(a[0])
# b.append(a[len(a)-1])
# print(b)

#####################
#  Another solution #
#####################
# a = [0, 5, 10, 15, 20, 25, 30]

# def function():
#     print([a[0], a[-1]])

# function()

#########################
#####  Exercise 13  #####
#########################
# Write a program that asks the user how many Fibonnaci numbers to generate and then generates them. Take this opportunity to think about how you can use functions. 
# Make sure to ask the user to enter the number of numbers in the sequence to generate.
# Hint: The Fibonnaci seqence is a sequence of numbers where the next number in the sequence is the sum of the previous two numbers in the sequence. 
# The sequence looks like this: 1, 1, 2, 3, 5, 8, 13, …
#
########################
#####  Solution 1  #####
########################
# fibo_list = [1,1,2]
# num_fibo = int(input("How many fibonacci numbers do you want? "))
# num_fibo = num_fibo-3
# while num_fibo > 0:
#     fibo_list.append(fibo_list[len(fibo_list)-1] + fibo_list[len(fibo_list)-2])
#     num_fibo -= 1
# print(fibo_list)

########################
#####  Solution 2  #####
########################
# def fibonacci():
#     num = int(input("How many fibonacci numbers to generates?:"))
#     i = 1
#     if num == 0:
#         fib = []
#     elif num == 1:
#         fib = [1]
#     elif num == 2:
#         fib = [1,1]
#     elif num > 2:
#         fib = [1,1]
#         while i < (num - 1):
#             fib.append(fib[i] + fib[i-1])
#             i += 1
#     return fib
# print(fibonacci())
# input()


#########################
#####  Exercise 14  #####
#########################
# Write a program (function!) that takes a list and returns a new list that contains all the elements of the first list minus all the duplicates.
#
# Extras:
#
# Write two different functions to do this - one using a loop and constructing a list, and another using sets.
# Go back and do Exercise 5 using sets, and write the solution for that in a different function.
########################
#####  Solution 1  #####
########################
# import random
# import sys
# lowest_num     = int(input("Enter lowest number in list: "))
# highest_num    = int(input("Enter highest number in list: "))
# if highest_num <= lowest_num:
#     print("Highest number must be higher than lowest number!")
#     sys.exit()
# num_of_numbers = int(input("Enter length of list: "))
# list1 = [random.randrange(lowest_num,highest_num+1) for i in range(0,num_of_numbers)]  # generate list
# list1.sort()
# print(list1)
# list2 = []
# list2 = list(dict.fromkeys(list1))
# print(list2)

########################
#####  Solution 2  #####
########################
# import random #<--import random library

# def duplicates():
#     alist = random.sample(range(0, 15), 10)        # Creating a list of interval from 0 to 14 with 10 integer
#     alist.sort()
#     b = []                                         # Creating list 'b' to insert the "duplicate-free" integers
#     for num in alist:                              # Assigning "num" variable for integers in "alist"
#         if num not in b:                           # Checking if present in "b" list
#             b.append(num)                          # Add to "b" list if not already there
#     return b                                       # return of function
# result = duplicates()                              # Turning Output of function into variable
# print(result)                                      # Printing list

#########################
#####  Exercise 15  #####
#########################
# Write a program (using functions!) that asks the user for a long string containing multiple words. Print back to the user the same string, except with the words in backwards order.

########################
#####  Solution 1  #####
########################

# def reverse_string():
#     string_to_reverse = input("Enter a string with at least 2 words: ")    # User input inserted in variable "string_to_reverse"
#     print(string_to_reverse)
#     split_string = string_to_reverse.split()                               # Splitting 
#     print(split_string)                                                    # Show the result of the split
#     result = split_string[-1::-1]                                          # reversing the splitted string
#     output = " ".join(result)
#     print(output)
# reverse_string()

########################
#####  Solution 2  #####
########################

# string=str(input("Enter your string whatever you like : "))
# print("You entered: ", string)
# result=string.split(" ")
# print("The result of split:", result)
# result=result[::-1]
# print("Reverse the result: ", result)
# result=" ".join(result)
# print("The formated result using join:", result)

#########################
#####  Exercise 16  #####
#########################
# Write a password generator in Python. 
# Be creative with how you generate passwords - strong passwords have a mix of lowercase letters, uppercase letters, numbers, and symbols. 
# The passwords should be random, generating a new password every time the user asks for a new password. 
# Include your run-time code in a main method.
#for c in (chr(i) for i in range(33, 34)):
#    print(c)
import random
def get_char():
    random_nummer = random.randint(33,127)
    pchar = str(chr(random_nummer))
    #print("Random char: ", pchar)

num_of_chars = int(input("Enter number of chars in your password: "))
wordpass = str()
for i in range (num_of_chars):
    wordpass += str(get_char())
    print("char i loop: ", str(get_char()))
print(wordpass)    

