This project is built using Cmake and Makefiles in order to allow users to easily run our code and tets it.<br/>
Please follow these necessary steps: <br/>
1. Clone the project with: <br/>
    `git clone https://github.com/OmarJabri7/Cycle_Buddy.git`<br/>
2. Change directorites and relocate in Cycle_Buddy project: <br/>
    `cd Cycle_Buddy`<br/>
3. Link the necessary executables and libraries using CMake: <br/>
    `cmake .`<br/>
4. Build the project using make: <br/>
    `make`<br/>
5. Before Testing and Running the system: <br>
    Be sure to either use our GPIO setup, or change to your own in: <br>
    [GPIO numbering](src/gpio_def.h)
6. Generate Unit tests and check if all components pass:<br>
   `make test`<br>
7. Run the test file labeled Cycle_Buddy: <br/>
    `./Cycle_Buddy`<br/>
<b>Youtube Links</b>: <br>
[**How to setup the system**](https://www.youtube.com/watch?v=VLvaPXP31dk)<br>
[**How to run the system (full flow of execution example)**](https://www.youtube.com/watch?v=jFNNWsNNDZw)
<br><br><br />