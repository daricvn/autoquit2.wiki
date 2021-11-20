Autoquit2 aim for multi-platform application. We should use WebView to achieve this.

For the core to render, we will use Chromium Embedded Framework, and the best library to use is Chromely.

About language to write the front-end, we decided to use SolidJS and Tailwind CSS.

To start writing front-end, you should:

## Preparation
Install NodeJS

Install Visual Studio Code or other IDE that supports SolidJS with an Extension.

## Start to develop UI with SolidJS
- Go to Autoquit.WebView/solidjs
- Open it using the IDE and open terminal command and type
`npm i`
- After that, to run the UI on Browser, you can type
`npm run dev`

## Why SolidJS
Our application use WebView to render to the user. WebView deliver a very great user experience and effects.

However, it has a drawback relating to memory usage. All Chromium Browser does. To optimize usage memory, we should use a framework that performance friendly, memory friendly and NO VIRTUAL DOM!

For more information, start learning SolidJS here: https://www.solidjs.com/