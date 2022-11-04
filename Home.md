# Welcome to the React Beginner Training Module
This training module is designed to get you started with React by briefly covering some of the fundamental concepts and then demonstrate how to build a basic TicTacToe application with React. It will also introduce Vite, a front-end toolchain that makes developing with React quick and easy.

## Requirements to get started
- Node.js (v16 or higher)
  - You can check your installation and version by typing `node -v` in a terminal.
  - You can [download Node.js here](https://nodejs.org/en/download/)
- [Visual Studio Code](https://code.visualstudio.com) (Recommended)
- Basic understanding of JS [object destructuring assignment](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment) and [arrow functions](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/Arrow_functions)

## Training Module Overview



### Learning Objectives
- Create a starter project with Vite
- Use JSX format to dynamically render HTML
- Create and use a function component
- Understand the lifecycle of a component
- Understand state management using React Hooks

## Introduction to React (What is React)


## Starting a React Project with Vite


## Using JSX to interop JS and HTML


## React Components


## Common React Hooks

### useState

### useEffect

### useRef


## Component Lifecycle


## Lab
In this section of the training module we are going to develop a simple TicTacToe application that leverages many of the React concepts that were explained above.

Code snippets provided in this tutorial may contain comments `// like this...` indicating the location of surrounding code. These comments are purely to help provide context and do not need to be copied into your project.

### Getting Started
Start off by downloading our [starter files](https://github.com/Nomnivore/react-tictactoe/tree/starter) to your local machine, which contain a barebones React/Vite app containing a bit of the boilerplate code and CSS styles for the project.

Open the project in VSCode and open a terminal by clicking `Terminal->New Terminal` at the top of your screen.

Run the following command in your terminal to install  the necessary dependencies:
```console
npm install
```
If you get an error here, you most likely do not have Node.js properly installed on your machine, or it is out of date.

Next, we'll start a live development server by running the following command so that we can see our changes locally whenever we save:
```console
npm run dev
```

### Creating the board
The basic concept is to store our X and O placement data in an array and use React to convert that into the 3x3 board on the screen.

The first thing we will need to do is create a variable containing our board's current state. 
To do that, we will use the `useState` hook to allow this data to persist between renders.

**Add the following line** at the top inside the App function component in `App.jsx`:
```js
// function App() {

const [squares, setSquares] = useState(new Array(9).fill(null));
```

We are going to use a helper function within our App component to create a series of 9 `Square` components to represent this array. Take note of the `Square.jsx` file, which contains a nearly empty component, and how we have already imported it in `App.jsx` using destructuring syntax:
```js
// App.jsx
import { Square } from "./Square";
```

**Add the following function** inside the App component:
```jsx
// const [squares, ...

function renderSquares() {
  const arr = [];

  for (let i = 0; i < squares.length; i++) {
    arr.push(
      <Square
        key={i}
        idx={i}
        value={squares[i]}
      />
    );
  }

  return arr;
}

// return (...
```
Few things to note here. We are using JSX inside of the `arr.push()` method, showing that you can utilize JSX elements anywhere within your code. In particular, we have a `<Square />` component and are passing a few parameters (properties) with its construction:
* `key`: React requires this parameter whenever you have a bunch of components in an array-like structure. We can't access it directly.
* `idx`: Because we can't access the key ourselves, we need to set an extra property to track the element's index in the array.
* `value`: This will be what the Square renders inside of it on the screen.

Now, lets **add this function** inside of our App's return statement JSX, in the `board` div:
```jsx
<div className="board">
  {renderSquares()}
</div>
```

Your app should now look something like this: 

![image](https://user-images.githubusercontent.com/6979410/199864745-d296b3a6-4759-4b50-9bc4-c05f5bbf7f26.png)

Next we need to add our properties to the `Square.jsx` and make them display their proper value.

**Change the Square component declaration line** to look like this:
```jsx
// Square.jsx
export const Square = ({ idx, value }) => {
```

**Replace the content inside the return statement div** with the `value` property:
```js
// return (
<div className="square">
  {value}
</div>
```

### Adding click functionality and alternating turns
