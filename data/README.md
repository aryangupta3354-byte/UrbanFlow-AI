# Dataset

The project uses the Metro Interstate Traffic Volume dataset (UCI dataset ID 492):
https://archive.ics.uci.edu/dataset/492/metro+interstate+traffic+volume

The raw dataset is not redistributed in this repository. The notebook retrieves it using `ucimlrepo` (`fetch_ucirepo(id=492)`). The notebook documents timestamp cleaning and consolidation choices and writes processed CSVs to its output directory when executed.
