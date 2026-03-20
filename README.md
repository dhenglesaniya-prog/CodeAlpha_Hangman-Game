# CodeAlpha_Hangman-Game
import random
words= ["apple","tiger","chair","river", "music"]
word= random.choice(words)

guess_letters = []
attempts = 6

print("welcome to Hangman Game")

while attempts > 0:
    display =" "
    for letter in word:
        if letter in guess_letters:
            display += letter + " "
        else :
            display += "_ "
    print("word:",display)
    if "_" not in display:
        print("congratulations! you guess the word.")
        break
    guess = input("enter a letter:")
    guess_letters.append(guess)
    if guess not in word:
        attempts -=1
        print("wrong guess! Attempts left:", attempts)
    if attempts ==0:
        print("Game Over! The word was :",word)
