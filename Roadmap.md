
1. Get the starting files

    a. Download Google's [Drive File Stream](https://support.google.com/drive/answer/7329379). It should have unlimited storage when you sign in with your UCSC account. 

    b. For now, find the shared data [here](https://drive.google.com/drive/folders/1nq_o-KyRZtedfqk7_ee-6tQRPcwKYI99?usp=sharing); I think I've also shared it with you, so hopefully it can be connected to File Stream ¯\_(ツ)_/¯

2. Figure out which galaxies we already have images of and which galaxies need downloaded images.

    a. Read in the lists of the downloaded galaxy ids and all possible galaxy ids. There's a bunch of ways you can do this. Using functions like `open` and `readline` will give you the greatest understanding for what's going on behind the scenes ([here's some background](http://www.practicepython.org/exercise/2014/12/06/22-read-from-file.html)). Using numpy's [`loadtxt`](https://docs.scipy.org/doc/numpy-1.15.0/reference/generated/numpy.loadtxt.html) will be simpler but more of a "black box".  (To use numpy, you'll need to "import" it, e.g. `import numpy as np; np.loadtxt("my_file.txt")`

    b. Create a list of the ids that are present in "all" ids but missing from the galaxy ids.  Make this into a function that takes 2 lists as inputs and returns a list as an output.

    c. Create a few test cases to make sure this function is working properly. E.g. `my_function([0, 1, 2], [0,]) == [1, 2]`

3. Get information about the missing galaxies

    a. I'll create a simple version of the sky coordinates ("Right Ascension" and "Declination"), the mass and the distance ("redshift") for each galaxy.

    b. Filter out any galaxy information for galaxies we've already downloaded. 

    c. For the remaining galaxies, create a python `dict` that takes the galaxy id as a key, and contains the coordinates, mass and distance as the values. (So you should be able to access it like `specific_galaxy_information = galaxy_information_dict[2394929129]`). You can choose to hold the information however you like (`list`, `tuple`, `dict`, `namedtuple`, etc)

    c. Next, we want to prioritize which galaxies to download first. To start, let's get a list (or array, etc) of the galaxy ids, in order of stellar mass (so lowest mass galaxies first). For now it's probably worth just using [`argsort`](https://docs.scipy.org/doc/numpy-1.15.1/reference/generated/numpy.argsort.html) from numpy. 

4. Create a script to start downloading these galaxies.

    a. Create a free HSC account: https://hsc-release.mtk.nao.ac.jp/datasearch/new_user/new

    b. I'll provide a sample script that you can start from. But if you get here faster than me, you could take a look at [this notebook](https://github.com/egentry/dwarf_photo-z/blob/master/dwarfz/data/get_training_galaxy_images.ipynb), specifically the bit after "Get the images from the quarry".

    c. Don't download all of them yet; we'll worry about that later. Just make sure it's working for a few galaxies.

5. Create a few sample images. (Combine 3 of the bands into an RGB image)

    a. We'll talk about how to use DS9 to get a sense of what the images "should" look like. For now, just get DS9 installed ([link](http://ds9.si.edu/site/Home.html)).

    b. We'll talk about how to use astropy to read in `.fits` files. ([link](http://docs.astropy.org/en/stable/io/fits/))

    c. We'll talk about some standard image plotting tools (like matplotlib's [`imshow`](https://matplotlib.org/api/_as_gen/matplotlib.pyplot.imshow.html))

    d. We'll talk about "stretch" functions used in astronomy to give more useful dynamic ranges to the images.

6. Get the code running as a big batch on my desktop

    a. Adapt the code so it can be run as a script from the command line. (E.g. `python download_images.py file_with_list_of_galaxies_to_download.csv`)

    b. We'll talk about how how to `ssh` into my machine, how to `scp` (copy) things from your machine to mine, and how to use `screen` to start long-running jobs.

    c. We'll talk about how to "commit", "push" and "pull" the code  in order to get it on my desktop via git/github.

    d. Somehow I'll figure out how to link it up to the Google drive folder.
