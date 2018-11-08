
1. Get the starting files

    a. Download Google's [Drive File Stream](https://support.google.com/drive/answer/7329379). It should have unlimited storage when you sign in with your UCSC account. 

    b. For now, find the shared data [here](https://drive.google.com/drive/folders/1nq_o-KyRZtedfqk7_ee-6tQRPcwKYI99?usp=sharing); I think I've also shared it with you, so hopefully it can be connected to File Stream ¯\\\_(ツ)\_/¯

2. Figure out which galaxies we already have images of and which galaxies need downloaded images.

    a. Read in the lists of the downloaded galaxy ids and all possible galaxy ids. There's a bunch of ways you can do this. Using functions like `open` and `readline` will give you the greatest understanding for what's going on behind the scenes ([here's some background](http://www.practicepython.org/exercise/2014/12/06/22-read-from-file.html)). Using numpy's [`loadtxt`](https://docs.scipy.org/doc/numpy-1.15.0/reference/generated/numpy.loadtxt.html) will be simpler but more of a "black box".  (To use numpy, you'll need to "import" it, e.g. `import numpy as np; np.loadtxt("my_file.txt")`

    b. Create a list of the ids that are present in "all" ids but missing from the galaxy ids.  Make this into a function that takes 2 lists as inputs and returns a list as an output.

    c. Create a few test cases to make sure this function is working properly. E.g. `my_function([0, 1, 2], [0,]) == [1, 2]`

3. Get information about the missing galaxies

    a. The `galaxy information` directory in the shared google drive contains information about each galaxy. There's one big file `galaxy_information.csv` which includes everything, but is harder to read in. The other files are simpler: `ra` and `dec` are the coordinates (Right Ascension and Declination are particular sky coordinates, and are analogous to longitude and latitude respectively); `log_mass` is mass of the stars in the galaxy where: `log mass = log_10(mass of stars / mass of our sun)`; `redshift.csv` is effectively distance (here's some [background on redshift](https://astronomy.swin.edu.au/cosmos/c/cosmological+redshift), often shortened to "z"). All of these are in the same order as `ids_all.csv`.

    b. Read in the galaxy information. It'll be easier to start by using the individual files and reading it in the same way as you read in the ids.  A more complex approach would be to use the `pandas` package to read in the combined `galaxy_information.csv` table. (We can talk more about that later, but you would use `import pandas as pd; pd.read_csv(galaxy_information.csv)`, and then you get access to a bunch of data manipulation tools outlined [on the pandas webpage](https://pandas.pydata.org/pandas-docs/stable/10min.html))


    b. If you read in the files individually, now it's time to combine it to keep it a bit cleaner. In particular, it'd be good to make sure we keep the information connected to the right id, even if the order of the ids gets shuffled (which might have happened when creating the list of "undownloaded" ids. So, for the remaining galaxies, create a [python `dict`](https://realpython.com/python-dicts/) that takes the galaxy id as a key, and contains the coordinates, mass and distance as the values. (So you should be able to access it like `specific_galaxy_information = galaxy_information_dict[2394929129]`). You can choose to hold the information however you like (`list`, `tuple`, `dict`, `namedtuple`, etc). If you read in `galaxy_information.csv`, you can leave it as a `pd.DataFrame`, but drop the unnecessary rows + columns.

    c. Next, we want to prioritize which galaxies to download first. To start, let's get an list/array/etc of the galaxy ids, in order of stellar mass (so lowest mass galaxies first). For now it's probably worth just using [`argsort`](https://docs.scipy.org/doc/numpy-1.15.1/reference/generated/numpy.argsort.html) from numpy. So create a `numpy.array` of galaxy ids and an `numpy.array` of . (Or if you're using pandas, just use `sort_values` on your dataframe object.)

    d. Filter out any galaxy information for galaxies we've already downloaded. 


4. Create a script to start downloading these galaxies.

    a. Create a free HSC account: https://hsc-release.mtk.nao.ac.jp/datasearch/new_user/new

    b. Get the coordinates of 1 sample galaxy (the RA and the Dec).

    c. Check that there's a galaxy visible on the [hscMap tool](https://hsc-release.mtk.nao.ac.jp/hscMap/). It'll require that you already have an account. Click "go by coordinate" in the upper left, and enter the coordinates.  You might need to zoom in. If you don't see anything at the center, try another galaxy. You shouldn't have to try more than 1-2 coordinates before you get something. (Note, these will be _small_ galaxies! Don't expect something huge.) Maybe take a screenshot you can refer back to in the future parts. 

    d. Download the image manually using [the DAS Quarry](https://hsc-release.mtk.nao.ac.jp/das_quarry/).  Get an image 20 arcseconds wide (see the `Center & size` portion, where sw and sh are the half the width + height, in arcseconds).  Get all broad bands (g, r, i, z, y).

    f. At this point I'll show you how to start exploring astronomy `fits` images using DS9.

    g. Now do the same for the `Upload list` option at the bottom. Do it for the same galaxy as above, for 5 bands 

    h. [This might be easiest to do in person]. Now do the same from the command line using curl ([info](https://hsc-release.mtk.nao.ac.jp/das_quarry/manual.html#exttools)). I think Windows comes with curl preinstalled these days. In the worst case you could: enable Windows Subsystem for Linux ([instructions](https://docs.microsoft.com/en-us/windows/wsl/install-win10)), and then install ubuntu (or another linux distribution) from the windows store.

    i. [Work in progress!] Now adapt my script (yet to be given to you) to download that same galaxy from the command line. (I know this is redundant, but it's a good way to check that things are working properly). I'll provide a sample script that you can start from. But if you get here faster than me, you could take a look at [this notebook](https://github.com/egentry/dwarf_photo-z/blob/master/dwarfz/data/get_training_galaxy_images.ipynb), specifically the bit after "Get the images from the quarry".

    j. Don't download all of them yet; we'll worry about that later. Just download a few to make sure it's working.

5. For a few galaxies, turn the data into viewable images. (Combine 3 of the bands into an RGB `.png` image). This sort of got folded into point 4f.

    a. We'll talk about how to use DS9 to get a sense of what the images "should" look like. For now, just get DS9 installed ([link](http://ds9.si.edu/site/Home.html)).

    b. We'll talk about how to use astropy to read in `.fits` files. ([link](http://docs.astropy.org/en/stable/io/fits/))

    c. We'll talk about some standard image plotting tools (like matplotlib's [`imshow`](https://matplotlib.org/api/_as_gen/matplotlib.pyplot.imshow.html))

    d. We'll talk about "stretch" functions used in astronomy to give more useful dynamic ranges to the images.

6. Get the code running as a big batch on my desktop

    a. Adapt the code so it can be run as a script from the command line. (E.g. `python download_images.py file_with_list_of_galaxies_to_download.csv`)

    b. We'll talk about how how to `ssh` into my machine, how to `scp` (copy) things from your machine to mine, and how to use `screen` to start long-running jobs.

    c. We'll talk about how to "commit", "push" and "pull" the code  in order to get it on my desktop via git/github.

    d. Somehow I'll figure out how to link it up to the Google drive folder.
