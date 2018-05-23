Welcome to the Codecademy-Intro_to_Data_Analysis wiki!

import numpy as np 

#Save cupcake recipe
cupcakes = np.array([2,0.75,2,1,0.5])

#Save cupcake recipe file
recipes = np.genfromtxt('recipes.csv',delimiter=',')

#Select eggs from the 3rd column
eggs = recipes[:,2]

#Determine which recipes require one egg, yielding a True/False array
eggs_1 = eggs == 1
#The Pancakes and Cookies recipes require 1 egg each

#Select the data from the cookies recipe
cookies = recipes[2,:]

#Figure the ingredients you would need for a double batch of cupcakes

double_batch = recipes[1,:]*2

#Make a grocery list comprising of the ingredients needed for the cookies and the double batch of cupcakes 
grocery_list = double_batch + cookies



print cupcakes
print recipes
print eggs
print eggs_1
print cookies
print double_batch
print grocery_list