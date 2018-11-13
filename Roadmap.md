
1. ✔️ Get the starting files

    a. ✔️ Download Google's [Drive File Stream](https://support.google.com/drive/answer/7329379). It should have unlimited storage when you sign in with your UCSC account. 

    b. ✔️ For now, find the shared data [here](https://drive.google.com/drive/folders/1nq_o-KyRZtedfqk7_ee-6tQRPcwKYI99?usp=sharing); I think I've also shared it with you, so hopefully it can be connected to File Stream ¯\\\_(ツ)\_/¯

2. ✔️ Figure out which galaxies we already have images of and which galaxies need downloaded images.

    a. ✔️ Read in the lists of the downloaded galaxy ids and all possible galaxy ids. There's a bunch of ways you can do this. Using functions like `open` and `readline` will give you the greatest understanding for what's going on behind the scenes ([here's some background](http://www.practicepython.org/exercise/2014/12/06/22-read-from-file.html)). 
    
    b. ✔️ Create a list of the ids that are present in "all" ids but missing from the galaxy ids.  Make this into a function that takes 2 lists as inputs and returns a list as an output.

    c. ✔️ Create a few test cases to make sure this function is working properly. E.g. `my_function([0, 1, 2], [0,]) == [1, 2]`

3. Get information about the missing galaxies

    a. ✔️ The `galaxy information` directory in the shared google drive contains information about each galaxy. There's one big file `galaxy_information.csv` which includes everything, but is harder to read in. The other files are simpler: `ra` and `dec` are the coordinates (Right Ascension and Declination are particular sky coordinates, and are analogous to longitude and latitude respectively); `log_mass` is mass of the stars in the galaxy where: `log mass = log_10(mass of stars / mass of our sun)`; `redshift.csv` is effectively distance (here's some [background on redshift](https://astronomy.swin.edu.au/cosmos/c/cosmological+redshift), often shortened to "z"). All of these are in the same order as `ids_all.csv`.

    b. ✔️ Read in the galaxy information. It'll be easier to start by using the individual files and reading it in the same way as you read in the ids.

    c. Create a dictionary with the information for every galaxies. The purpose of this is ultimately to be able to filter out the information for the galaxies we don't care about.  The "keys" for the python `dict` should be the galaxy ids (remember to strip out `'\n'`!). The values should be something like a list of the information for that galaxy. (e.g. `my_dict[2394929129] = [ra_i, dec_i, redshift_i, log_mass_i]`).

    d. Now get a dictionary with just the galaxies we care about. You could delete ids we don't want, or create a new dictionary where you only add the ones we do want. Whatever works for you.

<details>
 <summary>Sidenote: More complicated ways to read in files</summary>
These will be simpler, but more of a "blackbox" and probably better to avoid when you're just getting started with coding.

 i. Using numpy's [`loadtxt`](https://docs.scipy.org/doc/numpy-1.15.0/reference/generated/numpy.loadtxt.html) will be simpler but more of a "black box".  (To use numpy, you'll need to "import" it, e.g. `import numpy as np; np.loadtxt("my_file.txt")`

 ii. Using the `pandas` package will be even more powerful for most types of `csv` files, like `galaxy_information.csv`. You would use `import pandas as pd; df = pd.read_csv(galaxy_information.csv)`, and then you get access to a bunch of data manipulation tools outlined [on the pandas webpage](https://pandas.pydata.org/pandas-docs/stable/10min.html)). This makes the filtering process much easier: `df[df.HSC_id.isin(undownloaded_ids)]`

</details>

<details>
 <summary>Sidenote: Other ways to keep track of galaxy information</summary>
For dictionaries, we need a "key-value" pair, and each key and value can only be one object each --- but this is annoying since we have multiple values we want to store (ra, dec, etc...). The simplest thing you could do is use a `list`, suggested above, and like you've already done. But this can cause errors, because you might accidentally forget whether "ra" or "dec" is in the first spot.

Some ways to fix this:
 - create a `dict` for each set of values (e.g. `dict_i["ra"] = ra; dict_i["dec"] = dec; overall_dict[galaxy_id] = dict_i`. This creates a nested set of dictionaries (a dictionary, that contains dictionaries)
 - use [`namedtuples`](https://docs.python.org/3/library/collections.html#collections.namedtuple). It's similar to a `list` (or a `tuple`), except you also "name" each position (e.g. you can always say the `my_tuple["ra"]` works the same as `my_tuple[0]`.
 - [`dataclasses`](https://docs.python.org/3/library/dataclasses.html) : these are brand new to python, and pretty shiny, but it's probably better to start by understanding what "classes" are

</details>



4. Create a script to start downloading these galaxies.

    a. Create a free HSC account: https://hsc-release.mtk.nao.ac.jp/datasearch/new_user/new

    b. Get the coordinates of 1 sample galaxy (the RA and the Dec).

    c. Check that there's a galaxy visible on the [hscMap tool](https://hsc-release.mtk.nao.ac.jp/hscMap/). It'll require that you already have an account. Click "go by coordinate" in the upper left, and enter the coordinates.  You might need to zoom in. If you don't see anything at the center, try another galaxy. You shouldn't have to try more than 1-2 coordinates before you get something. (Note, these will be _small_ galaxies! Don't expect something huge.) Maybe take a screenshot you can refer back to in the future parts. 

    **at this point, wait, and we'll talk about the next steps in person!** If you want more to do, you could either try more of the [PracticePython](practicepython.org/) exercises, or look into the basis of [`numpy` arrays](https://cs231n.github.io/python-numpy-tutorial/#numpy)

## We might not get to this; we might shift gears to work with Jiaxuan
4.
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
