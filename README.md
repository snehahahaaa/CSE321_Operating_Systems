# CSE321_Operating_Systems

# SimpleFS Project

SimpleFS is a small file system project written in C. It shows how a basic file system stores files and information inside a disk image.

## Project Features

* Creates a 256 KB file-system image.
* Uses a superblock to store file-system information.
* Uses bitmaps to track used inodes and data blocks.
* Uses inodes to store file details.
* Creates a root directory containing `.` and `..`.
* Adds files to the root directory.
* Supports up to three direct data blocks for each file.
* Detects duplicate files, invalid images, full storage, and oversized files.

## Project Files

| File                 | Description                                                    |
| -------------------- | -------------------------------------------------------------- |
| `simplefs.h`         | Contains the structures, constants, and function declarations. |
| `simplefs_builder.c` | Creates and initializes a new SimpleFS image.                  |
| `simplefs_adder.c`   | Adds a file to an existing SimpleFS image.                     |
| `test1.txt`          | First sample file for testing.                                 |
| `test2.txt`          | Second sample file for testing.                                |
| `test3.txt`          | Third sample file for testing.                                 |

## File-System Layout

The disk image contains 64 blocks. Each block is 4096 bytes.

| Block       | Stored Information |
| ----------- | ------------------ |
| Block 0     | Superblock         |
| Block 1     | Inode bitmap       |
| Block 2     | Data bitmap        |
| Block 3     | Inode table        |
| Block 4     | Root directory     |
| Blocks 5–63 | File data          |

The file system contains 32 inodes. Inode 1 is used by the root directory.

## Requirements

This project can be run on Linux, Ubuntu, or Ubuntu through WSL.

Install the required tools:

```bash
sudo apt update
sudo apt install build-essential xxd
```

## Compile the Programs

Open the terminal inside the project folder.

Compile the image builder:

```bash
gcc -Wall -Wextra -std=c11 simplefs_builder.c -o simplefs_builder
```

Compile the file adder:

```bash
gcc -Wall -Wextra -std=c11 simplefs_adder.c -o simplefs_adder
```

## Create a SimpleFS Image

Run the following command:

```bash
./simplefs_builder --image disk.img
```

Expected output:

```text
SimpleFS image created successfully: disk.img
```

This command creates a new file named `disk.img`.

The image size is 262144 bytes, or 256 KB.

## Add Files to the Image

Add the first sample file:

```bash
./simplefs_adder --input disk.img --file test1.txt
```

Add the second sample file:

```bash
./simplefs_adder --input disk.img --file test2.txt
```

Add the third sample file:

```bash
./simplefs_adder --input disk.img --file test3.txt
```

Expected output:

```text
test1.txt added successfully to disk.img
test2.txt added successfully to disk.img
test3.txt added successfully to disk.img
```

The text files should be kept inside the same project folder.

## Check the Disk Image

Check the size of the image:

```bash
ls -l disk.img
```

View the superblock:

```bash
xxd -s 0 -l 64 disk.img
```

View the root directory entries:

```bash
xxd -s 16384 -l 320 disk.img
```

View the data of the first added file:

```bash
xxd -s 20480 -l 128 disk.img
```

## How the Image Builder Works

The `simplefs_builder` program performs the following steps:

1. Creates an empty 256 KB disk image.
2. Writes the superblock.
3. Marks the root inode as used.
4. Marks the root data block as used.
5. Creates the root directory inode.
6. Creates the `.` directory entry.
7. Creates the `..` directory entry.

## How the File Adder Works

The `simplefs_adder` program performs the following steps:

1. Opens the SimpleFS image.
2. Checks whether the image is valid.
3. Opens the source file.
4. Checks the size of the file.
5. Checks whether the file already exists.
6. Finds a free inode.
7. Finds the required free data blocks.
8. Copies the file data into the image.
9. Creates an inode for the new file.
10. Updates the inode and data bitmaps.
11. Creates a root-directory entry for the file.
12. Updates the size of the root directory.

## Project Limits

* Maximum file size: 12288 bytes or 12 KB.
* Maximum direct blocks per file: 3.
* Maximum file-name length: 58 characters.
* Only one root directory is supported.
* Subdirectories are not supported.
* File deletion is not supported.
* Extracting files from the image is not supported.
* Listing files through a separate program is not supported.

## Create a Fresh Image

To start again, run:

```bash
./simplefs_builder --image disk.img
```

This creates a fresh image and removes the files previously stored inside `disk.img`.
