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

## Testing

Java Classes Used:
Song.java is used to store constructors and gets the Artist, Song and Play Count.
Playlist.java is used to manage a list of songs and provides methods to add, remove, and print songs based on play count.
Main.java demonstrates how to use the Playlist class by adding songs, incrementing play counts, printing songs, and removing a song from the library.



<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-3567f654-7fff-8918-be0e-22488d27b24f"><div dir="ltr" style="margin-left:0pt;" align="left">

Test | Source Code | Expected Result | Actual Result
-- | -- | -- | --
Adding a Song | // Main Method for Adding a song to the existing List                case 1:                    System.out.println("Enter artist name:");                    String artist = input.nextLine();                    System.out.println("Enter song title:");                    String title = input.nextLine();                    System.out.println("Enter song title:");                    int playCount = input.nextInt();                    Song newSong = new Song(artist, title, playCount);                    album.addSong(newSong);                    System.out.println("Song added successfully!");                    break; | Using the Scanner for User input and then storing the Artist Name, Song Name and Play Count in the array. The Program should then go back to the menu and then the user can print the updated Playlist | ScreenShot 1

</div></b><!--EndFragment-->
</body>
</html>