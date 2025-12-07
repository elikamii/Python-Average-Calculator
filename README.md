# List of numbers for which we want to calculate the average
numbers = [10, 20, 30, 40, 50]

# Initialize variables
total_sum = 0
count = 0

# Calculate the sum and count using a for loop
for num in numbers:
    total_sum += num
    count += 1

# Calculate the average (Mean = Sum / Count)
if count > 0:
    average = total_sum / count
    print(f"The list of numbers is: {numbers}")
    print(f"The calculated total sum is: {total_sum}")
    print(f"The average (mean) is: {average}")
else:
    print("The list is empty. Cannot calculate the average.")
