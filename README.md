# swe-sr-1-3

## Setup

For guidance on setting up and submitting this assignment, refer to the Marcy lab School Docs How-To guide for [Working with Short Response and Coding Assignments](https://marcylabschool.gitbook.io/marcy-lab-school-docs/how-tos/working-with-assignments#how-to-work-on-assignments).

Here are some useful commands to remember.

```sh
npm i                   # install dependencies
git checkout -b draft   # switch to the draft branch before starting

git add -A              # add a changed file to the staging area
git commit -m 'message' # create a commit with the changes
git push                # push the new commit to the remote repo
```
## Question 1

Read the documentation for `findIndex` and `indexOf` on MDN:
- [findIndex](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/findIndex)
- [indexOf](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/indexOf). 

Explain the difference between the methods and explain when you would choose one over the other. Provide examples to enhance your response.

### Response
- `findIndex()` specific to ***array instances***, returns the `index` of the first element that meets the condition of the provided testing function ***(A function you write)***. If no elements satisfy the testing function, -1 is returned. Meaning if no element passes the test, then return -1.

In other words: It loops through an array and returns the first number that matches the condition and returns the index of where the position is in the array.

For example: Output: `// 1 `

- `indexOf()` method specific to ***array instances***, returns the ***first*** `index` at which a given element can be found in the array, or -1 if it is not present.

Meaning this method loops through an **array** and it keeps track and returns the **first** time a value appears. If it's not found then it returns -1.

Example:
```
const fruits = ['apple', 'banana', 'cherry'];

console.log(fruits.indexOf('orange')); // Output: -1
```

The greatest difference between `findIndex()` and `indexOf()` is `findIndex()` finds the index of the first number that matches the condition. `indexOf()` returns the index of the 1st time a number appears in an array. Depending on what you are trying to do you would use each method appropriately.

