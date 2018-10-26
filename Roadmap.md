
1. Get the starting files

    a. Download Google's [Drive File Stream](https://support.google.com/drive/answer/7329379). It should have unlimited storage when you sign in with your UCSC account.  I'll try to create a shared folder for both of us to use.

    b. We'll start off with a simplified version of the data. Later in the process I'll get you up-and-running with some of the more complex data.


2. Figure out which galaxies we already have images of and which galaxies need downloaded images.

    a. Create lists of all galaxy ids and downloaded galaxy ids. For right now only consider something "downloaded" if it has any of the iamge files. (Each image should have 5 "bands": G, R, I, Z, Y. Later we'll care about if we're missing one of the bands, but for now let's just say if it has any bands, then it's "downloaded").

    b. Create a list of the ids missing from the galaxy ids

    c. Make sure to create a simple test case of the your function to make sure it's returning the right values.

3. Get information about the missing galaxies

    a. I'll create a simple version of the sky coordinates ("Right Ascension" and "Declination"), the mass and the distance ("redshift") for each galaxy.

    b. Filter out any galaxy information for galaxies we've already downloaded. 

    c. For the remaining galaxies, create a python `dict` that takes the galaxy id as a key, and contains the coordinates, mass and distance as the values. (So you should be able to access it like `specific_galaxy_information = galaxy_information_dict[2394929129]`). You can choose to hold the information however you like (`list`, `tuple`, `dict`, `namedtuple`, etc)

    c. Next, we want to prioritize which galaxies to download first. To start, let's get a list (or array, etc) of the galaxy ids, in order of stellar mass (so lowest mass galaxies first). For now it's probably worth just using [`argsort`](https://docs.scipy.org/doc/numpy-1.15.1/reference/generated/numpy.argsort.html) from numpy. 

4. Create a script to start downloading these galaxies.

    a. Create a free HSC account.

    b. I'll provide a sample script that you can start from.

    c. Don't download all of them yet; we'll worry about that later. Just make sure it's working for a few galaxies.

5. Create a few sample images. (Combine 3 of the bands into an RGB image)

    a. We'll talk about how to use DS9 to get a sense of what the images "should" look like

    b. We'll talk about how to use astropy to read in `.fits` files.

    c. We'll talk about some standard image plotting tools (like matplotlib's [`imshow`](https://matplotlib.org/api/_as_gen/matplotlib.pyplot.imshow.html))

    d. We'll talk about "stretch" functions used in astronomy to give more useful dynamic ranges to the images.

6. Get the code running as a big batch on my desktop

    a. Adapt the code so it can be run as a script from the command line

    b. We'll talk about how to "commit", "push" and "pull" the code to github in order to get it on my desktop

    c. We'll talk about how how to `ssh` into my machine, and how to use `screen` to get it started.

    d. Somehow I'll figure out how to link it up to the Google drive folder.
