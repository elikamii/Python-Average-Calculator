# List of numbers for which we want to calculate the average
numbers = [10, 20, 30, 40, 50]

# Initialize variables
total_sum = 0
count = 0

# Cal# List of numbers for which we want to calculate the average
numbers = [10, 20, 30, 40, 50, 60]

# Calculate the sum using the built-in sum() function
total_sum = sum(numbers)

# Calculate the count using the built-in len() function
count = len(numbers)

# Calculate the average (Mean = Sum / Count)
if count > 0:
    average = total_sum / count
    print(f"The list of numbers is: {numbers}")
    print(f"The total sum (using sum()) is: {total_sum}")
    print(f"The count (using len()) is: {count}")
    print(f"The average (mean) is: {average}")
else:
    print("The list is empty. Cannot calculate the average.")
