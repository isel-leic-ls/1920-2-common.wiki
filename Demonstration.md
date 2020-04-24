# Demonstration Guide #

## Steps to reproduce in the phase 2 demonstration

Each group will have a maximum of 15 minutes for their demonstration.

1. Clone the group repo to a new folder.
1. Checkout the phase 2 tag (`0.2.*` tag).
1. Use gradle to clean and build the project.
1. Use gradle to clean and build the project again.
1. Run `OPTION /` command directly from the console (not from inside the application nor from the IDE). Ensure the application ends after showing the available commands.
1. List rooms directly from the console. Ensure the application ends after showing an empty list.
1. Start the application without any parameters and execute the following commands from inside the application.
1. Create two labels projetor and ac
1. List all labels in `text/plain`
1. Create two rooms, one with the two labels and another with the label projetor and a capacity of twenty
1. Get the details of the room with two labels in `text/html` format and output it to a file. Open the resulting file in a browser.
1. List all rooms, for each one of the following formats:
    * `text/plain` - output directly to the console.
    * `text/html` - output to a file. Open the resulting files in a browser.
1. Create user Miguel
1. Try to create a booking with a duration of two hours and four minutes
1. Create a booking for today with a duration of two hours for Miguel
1. Try to create a booking for Miguel that overlaps the previous one
1. Create a booking for tomorrow with a duration of thirty minutes in the room with two labels for Miguel
1. List all bookings of Miguel in `text/plain`
1. Create a room with a capacity of twenty and the label projetor

Use the format `text/plain` in the next commands

20. List all rooms with the labels projetor and ac
1. List all rooms with the label projetor and a capacity of twenty
1. List all rooms available on the period starting at tomorrow with a duration of thirty minutes with the label projetor.
1. Delete the last created booking
1. List all bookings of Miguel in `text/plain`
1. Exit the application.