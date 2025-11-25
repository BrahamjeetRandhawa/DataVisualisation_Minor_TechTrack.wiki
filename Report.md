# My journey report

* In this report I will evaluate my journey from scratch to a full form project. I will evaluate my growth within this project with competences.

## Oriantation and understanding
* I chose to use the OpenSkynetwork API, because this API gives me accurate flightdata and in real-time. The AviationStack API has its limitations due to the sign up to use the fligtdata. This gives me a limited number of tokens to test the API on my project. OpenSkynetwork however is free to use without any sign-up.

* The flightdata that I use will be rendered every 2 minutes, in order to preserver the token limit per day. To fix the lag issu that will occure when rendering with a time interval, I have implemented an animation that will stay up to data in between the interval. This animaton can be achieved by using the airplane horizontal speed and the heading of the airplane. With these informaton, the distance can be calculated.

* A problem I have encountered using the API dataset was the token usage. Which was partially fixed by limiting the fetching time, which makes the API refresh every 2 minutes on the globe. In order to preserver more data without the constant fetching, I have implemnted the localStorage for the flights. The localStorage stores the latest API data and keeps it cached. The cached data can be used on the globe. The scenarios for localStorage would be when the tokens for the days have reached its limit. localStorage can also be used to make the fetch processing more efficient by storing the cache and giving the cached information for a longer time, instead of 2 minutes. This will further delay the token use of the API.

* I have used AI in certain bits of my project. The biggest problem I was trying to fix was the performance issue with the globe and all the data. The zoom and drag would visually fail to correctly zoom or drag. It would hang at first and then do the action I was trying to do on the globe. This issue also had a big hit on the gpu and the battery of the laptop. The globe had to render 3D which makes sense to see a gpu spike when interacting. The problem with the globe was mostly optimization problems. For instance the drawing of each country on the screen was done by drawing them all one by one. This makes the globe drag slower, because every country has to redraw. This same problem was for the flights. The flights were given in very big chunks, which clutters the screen and also overloads the data on the screen. This has to change!

To change this, I have encountered AI and was able to improve the globe by:

* Removing the country-by-country drawing and make it one drawing to render

* Remove unnecessary code, which gives a very small improvement for the render problem

## Imagine and conceptualize
* I have rendered a globe from d3 for the interface. With the globe on the webpage, there is not much of visual changes necessary to achieve a good visualization. The globe will get all the attention on the screen, and the globe will be interactive to use by the client. For instance, when tapping on a flight on the map, it will show the flight status. 

As can be seen in the image beneath, the globe has been made with d3. The aircrafts will fly over the globe and will be rendered using fetch from the API.

<img width="500" height="249" alt="Bald_Globe" src="https://github.com/user-attachments/assets/ba4bd999-189d-40a5-947e-a6c503381631" />

* In order to give the user the correct user experience, I have implemented some easy to use gestures within the webpage. I have implemented the zoom gesture to get a more detailed view in a certain area. In order to see the flights on the other side of the globe, I have added the function to drag the globe. With this drag the user can easily see where the planes are flying.

The problem I have encountered using the drag function was its sensitivity. The sensitivity of the drag function can be changed accordingly, to achieve a certain drag behaviour. I had the problem that the drag function would be over sensitive in a zoomed area. Where the mouse and drag did not matched. 

In order to fix this problem I have used the following code:
<details>
<summary>Sensitivity code</summary>

`if (event.transform.k > 20) {
            sensitivity = 0.01;
        } else if (event.transform.k > 10) {
            sensitivity = 0.20;
        } else if (event.transform.k > 5) {
            sensitivity = 0.22;
        } else if (event.transform.k < 5) {
            sensitivity = 0.25;
        }`
</details>

* In order to visualize the airplanes on the map, I have used a svg from a svg maker. Here I have made an airplane to show the airplanes on the map with the right visuals. To get a beter user experience, I have implemented the airplane headings and the airplane size accordingly. If the airplane is heading south, then the airplanes nose will also face south. The size of the airplane svg is based on the real size of the airplane. 

* To further enhance the use of the aircrafts, I have implemented the 'card-info' within the webpage. With the card on the screen, the user can see at a glance what the airplane is about. The stats include information like, flying speed, altitude, heading, callsign, location in [long, lat]. The card be seen upon selecting an airplane on the map. The airplanes on the map also give a hint, to let the user know of the interaction. The hint can be seen in a size difference when hovered over.

* I also acquired the tooltip to give more subtle information to the user. With the use of tooltip, I have given the aircrafts on the screen information on hover. The information is the callsign. This can give user the idea of which aircraft is flying, without interacting with the aircraft. Espacially aircraft lovers can see it at a glance, and will have no problem identifying the aircraft.

I am using the tooltip mainly to show the user subtle hints, which involves minimal but critical information. Information that can be overwelming is set aside. When the user interacts with the aircraft, the user can see the other data of that aircraft on a card.

* To further enhance the user experience for the user, I have added animations to the interactions with the aircrafts. The flight-card now opens up from the tooltip, which gives the user a better experience in using the app. 

## Prototypen en uitwerken: data handling
* I am using server.js to parse the API data to the page. With this server.js the backend can complete its routing to the page without problems. The problem that could occur when connecting the API directly is a CORS problem. The CORS problem can occur due to the security of the browser, which does not want the API and frontend page on the same file.

* The data from the API is being processed in server.js and will be send to svelte to show the flights location on the globe. The API call is happening every 2 minutes to maintain the number of tokens per day for the API. In order to fix the flights spawning from point A to point B, I will implement an animation based on the location, speed and heading. This will be consistent and show the user the location more accurate, without fetching the API every second.

* I have implemented more UI elements for the user, in order to create a better visualization of the onscreen flights. I have implemented the hover effect with tooltip to clearly see which flight is which. With this I will further enhance the usability of tooltip by giving the click on a flight the right animation to open the card and to show even more information on the screen about the ongoing flight.

* In order to create a good visual for the globe and its planes, I have used a stock space wallpaper for the back. With this wallpaper, the user further engages in the globe and understands better what the globe is.

* The main file that gives data and stores data is the +page.svelte. This file is able to give components information on for example a certain id or key that needs to be obtained. The changes that happens after data parsing will be send to the +svelte.page. This then will change the parts on the screen that has been affected.

* I got into a problem where the api would not connect with vercel. In order to fix this for the project, I have made mockup data to provide as a fall safe on the globe. This way the globe always has flights to show.

## Prototypen en uitwerken: codekwaliteit
* In order to read the code correctly and to understand what is being coded within, I have made folders and files. These folders and files are useful to order each component of the webpage. I made a "Component" page to render the components that can be seen on the page. The components are made client side and will affect the UI.

Other elements I have made adjustments to, were the API fetching and cleaning, and the CSS file connection with other svelte components. With this I have multiple code files, that will export its code to one file. That one file will be rendered on the screen and can be shown to the user. 

## Vakkundig en onderzoeken ontwerpen
### What are the differences between Svelte and React, and what is actually better to use?
### When is one better than the other?
* Efficient coding
* Setup
* Error count
* Backend and front-end handling
* Overall features

#### Efficient coding

This metric measures how much code is required to achieve a simple result (Boilerplate).

React: React requires you to explicitly manage the lifecycle and rendering behavior. You often write more "boilerplate" code (wrapping functions in useCallback, managing dependency arrays in useEffect) to keep the app working.

Svelte: Svelte optimizes for developer flexibility. It can 

Verdict: Svelte is better. It requires less code to achieve the same functionality, which means fewer lines to read and maintain.

#### Setup

React: Setting up a basic React app is easy via Vite, but setting up a production-ready "Meta-framework" (like Next.js) involves a steep learning curve regarding "Client Components" vs. "Server Components."

Svelte: Svelte defaults to SvelteKit. The setup is incredibly fast, and the folder-based routing is intuitive. It feels like a complete product out of the box.

Verdict: Draw. Both use modern build tools (Vite), making the initial npm install process nearly identical.

#### Possible error count

React: Higher chance of getting "Stale Closures" and Dependency Array errors. Because React functions run every time a component renders, it is very easy for an intermediate developer to accidentally create infinite loops or performance bottlenecks by misusing useEffect.


Svelte: Chance of getting error to "Reactivity Loss. For instance when assigning a name, without assigning a let to the name, the UI won't update. However, this is generally easier to debug than React's rendering lifecycle.

Verdict: Svelte is better. Its "top-down" script execution is more aligned with how standard JavaScript works, leading to fewer logical errors for the developer.

#### Backend and Front-end handling

React: Offers React Server Components (RSC), allowing you to render components on the server for zero-bundle-size on the client. It is powerful but complex to master.

Svelte (SvelteKit): Uses a +page.server.js pattern that is incredibly simple. It clearly separates "Backend logic" from "Frontend UI" within the same directory.

Verdict: React is better for enterprise scale; Svelte is better for developer clarity. If you need complex caching and edge-network rendering, React wins. For standard apps, "SvelteKit" is much easier to use.

#### Overall features

React: A "Library." It does one thing (rendering) well. You must find external libraries for animations, global state, and styling. This creates "decision fatigue."

Svelte: A "Framework." It includes scoped CSS, global state management (Stores), and a physics-based motion/transition engine built-in.

Verdict: Svelte is better. You don't need to search for libraries; the essential tools are part of the core package.

### Verdict

If the goal is to demonstrate efficient, clean and user-friendly coding with a focus on the UI interaction, "Svelte" is the better choice. But if the goal is to demonstrate complex architectural planning and integration with heavy backend systems, then React is the better option.