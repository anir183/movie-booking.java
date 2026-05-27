> [!IMPORTANT]
> This is the state of the project when the prototype was submitted to the P.B.
> Academic School 2023 Hackathon and won the First Prize.

# Movie Booking Simulation
A simple movie booking app simulation made in pure JAVA, with default UI
libraries like JSwing and JavaAWT that comes with a stock JAVA install. Stores
data in the filesystem within .txt files.   

This was made for a Hackathon organised by [P.B. Academic School](https://pbacademic.com/) 
in 2023.

## Preview
<p align="center">
  <img src="./Assets/1.png"/>
</p>  

<p align="center">
  <img src="./Assets/2.png"/>
</p>

## Pictures with Labels
<details>
<summary>Home Screen</summary>
<img src="./Assets/1.png"/>
</details>  
  
<details>
<summary>Movie List Screen</summary>
<img src="./Assets/2.png"/>
</details>  
  
<details>
<summary>Movie Details Select</summary>
<img src="./Assets/3.png"/>
</details>  
  
<details>
<summary>Login or Registration</summary>
<img src="./Assets/4.png"/>
</details>  
  
<details>
<summary>Seat Matrix</summary>
<img src="./Assets/5.png"/>
</details>  
  
<details>
<summary>Selecting Seats</summary>
<img src="./Assets/6.png"/>
</details>  
  
<details>
<summary>Bill Summary</summary>
<img src="./Assets/7.png"/>
</details>  
  
<details>
<summary>Booking Confirmation</summary>
<img src="./Assets/8.png"/>
</details>  
  
<details>
<summary>Booking History</summary>
<img src="./Assets/9.png"/>
</details>  
  

## Problem Statement
"Build a simple TUI or GUI Movie Booking Software in either Python or JAVA using
only built-in libraries or packages that come with a base installation of the
language."

## Other Details
* Time Provided: 7 days
* Tech Stack: JAVA and stock libraries
* Result: 1st Prize
* Last Tested On: ArchLinux with JDK-25-temurin

## Caveats
* Uses locally stored .txt files for data storing with a hacky custom format
* Pretty sure the cancellation button on the history page does not work

## Quick Run
Go to the root folder containing the Src/ folder and run the following commands
in the terminal  
  
Using bash for this example, translate to other shells:
`NOTE`: You need to copy the sample data and assets to the compiled bin folder

```bash
mkdir Out/
javac -d Out/ @sources.txt
cp -R SampleData/ Out/Data
cp -R Src/Assets/ Out/Assets
cd Out/
java Main
```
