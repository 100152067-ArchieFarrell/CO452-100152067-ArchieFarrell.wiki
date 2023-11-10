# CO452 - CW1 - Archie Farrell

## CW1 Assignment Requirements:
1. Add a new song to the list of songs.
2. Remove a new song from the list of songs.
3. Print a list of all the songs stored.
4. Print a list of songs over a given number of plays.

### Song Data for Playlist:
![image](https://github.com/100152067-ArchieFarrell/CO452-100152067-ArchieFarrell/assets/98536488/b7a6cd49-4221-4004-b149-c142da30448f)

## Design

The Menu System/ Features created:

1. Add a Song to the Collection
2. Remove a song from the collection
3. Print a list of songs.
4. Print a list of songs over a inputted number of plays.
5. Exit

Use Case Diagram:

![image](https://github.com/100152067-ArchieFarrell/CO452-100152067-ArchieFarrell/assets/98536488/0ad7c9f7-96cb-4d2c-b638-2faf37470210)

Classes diagrams:
![image](https://github.com/100152067-ArchieFarrell/CO452-100152067-ArchieFarrell/assets/98536488/59f5995a-75d9-428e-9988-cc03b3d6e21f)


## Testing

Java Classes Used:
Song.java is used to store constructors and gets the Artist, Song and Play Count.
Playlist.java is used to manage a list of songs and provides methods to add, remove, and print songs based on play count.
Main.java demonstrates how to use the Playlist class by adding songs, incrementing play counts, printing songs, and removing a song from the library.

### All Testing Screenshots are below

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-d770d231-7fff-6900-6875-1b6df32c9147"><div dir="ltr" style="margin-left:0pt;" align="left">

Test | Source Code | Expected Result | Actual Result
-- | -- | -- | --
Adding a Song | // Main Method for Adding a song to the existing List                case 1:                    System.out.println("Enter artist name:");                    String artist = input.nextLine();                    System.out.println("Enter song title:");                    String title = input.nextLine();                    System.out.println("Enter Play Count:");                    int playCount = input.nextInt();                    Song newSong = new Song(artist, title, playCount);                    album.addSong(newSong);                    System.out.println("Song added successfully!");                    break; | Using the Scanner for User input and then storing the Artist Name, Song Name and Play Count in the array. The Program should then go back to the menu and then the user can print the updated Playlist | ScreenShot 1 & 2
Removing a Song | // Main Method for removing Song from existing ArrayList                    case 2:                    System.out.println("Enter artist name of the song to remove:");                    String removeArtist = input.nextLine();                    System.out.println("Enter song title of the song to remove:");                    String removeTitle = input.nextLine();                    System.out.println("Enter Play Count of the song to remove");                    int removePlayCount = input.nextInt();                    album.removeSong(removeArtist, removeTitle, removePlayCount);                    System.out.println("Song removed successfully!");                    break; | Using the Scanner for user input on what song they would like to be removed from the list. The user is then returned to the menu where if you print out all songs the deleted song will be removed | Screenshot 3 & 4
Print Song List | //Main Method for Printing songs from exsting ArrayList                case 3:                    System.out.println("All Songs:");                    album.printAllSongs();                    break; | User inputs option 3 on the menu and the list of songs is displayed. | Screenshot 5
Print Song List over inputted threshold | // Main Method for Priting songs over inputted Threshold from exsting ArrayList                    case 4:                    System.out.println("Enter play count threshold:");                    int playCountThreshold = input.nextInt();                    input.nextLine(); // Consume newline character after reading integer input                    System.out.println("Songs with more than " + playCountThreshold + " play(s):");                    album.printSongsOverPlayCount(playCountThreshold);                    break; | User selects option 4 and the program asks the user to enter the play count threshold. The program then outputs the songs over the user inputted threshold. | Screenshot 6
Exit Program | case 5:                    System.out.println("Exiting program. Goodbye!");                    input.close();                    System.exit(0);                    break; | When option 5 is selected by the user it stops the program. | Screenshot 7
Program Error | default:                    System.out.println("Invalid choice. Please try again.");            } | If the user enters an option that isn't available the program will return the menu for another go at selecting the option. | Screenshot 8

</div></b><!--EndFragment-->
</body>
</html>

## Screenshots

Screenshot 1:

![image](https://github.com/100152067-ArchieFarrell/CO452-100152067-ArchieFarrell/assets/98536488/b648716c-ceaa-4e53-abbb-256ed55f619d)

Screenshot 2:

![image](https://github.com/100152067-ArchieFarrell/CO452-100152067-ArchieFarrell/assets/98536488/0bfc3326-2a7a-4033-be24-c5f08b94c27e)

Screenshot 3:

![image](https://github.com/100152067-ArchieFarrell/CO452-100152067-ArchieFarrell/assets/98536488/344c95ac-1aaf-4653-9c48-4887171c3af0)

Screenshot 4:

![image](https://github.com/100152067-ArchieFarrell/CO452-100152067-ArchieFarrell/assets/98536488/573544f3-3be7-4e5f-b0d3-aa4cb6b155ec)

Screenshot 5:

![image](https://github.com/100152067-ArchieFarrell/CO452-100152067-ArchieFarrell/assets/98536488/8af2db05-a10d-4cd0-9352-b00533883013)

Screenshot 6:

![image](https://github.com/100152067-ArchieFarrell/CO452-100152067-ArchieFarrell/assets/98536488/d2dee291-797d-4244-8d96-2e4fc171870e)

Screenshot 7:

![image](https://github.com/100152067-ArchieFarrell/CO452-100152067-ArchieFarrell/assets/98536488/3237e32a-1385-4e49-bae1-c1d23bfdfc2f)

Screenshot 8:

![image](https://github.com/100152067-ArchieFarrell/CO452-100152067-ArchieFarrell/assets/98536488/a95af3a3-8b19-48d7-8e0d-4756d4b5dba4)


## Evaluation:

To Make my program more user friendly I would make the songs in the list number so they are easier to remove. At the moment all the details have to be entered to remove so can fail due to user error.

I would also make the menu more user friendly by implementing a table such as:
1.Add Song
2.Remove Song
3.Print Songs
4.Print Songs over certain threshold.  
5. Exit 
 
Overall I'm happy with how the application works and that it complies with all requirements.








