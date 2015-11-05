The rename-images.php script is used to iterate through tray spreadsheets to rename Emma's images from corresponding photography folders into the accession number-based filename convention.

1. Save Excel spreadsheets as CSV, and copy to `/Volumes/data03/Workgroup/OCRE/Roman Trays CSV/`
1. Rename CSV file to precisely match the tray number. The photography folder name should be identical to this.
1. Make sure the column headings are the same across all spreadsheets.
1. Run the script from the command line. It will iterate through all CSV files to rename the files. The process counts the number of images to start and end, for each CSV.

The `$csvDir`, `$imageInput`, and `$imageOutput` folders are defined by absolute paths. They may be altered for non-Roman trays (e.g., Seleucid).

Results of the process are written to rename-images.log, which is stored in the path local to this PHP script. This script may be stored and executed from any path on the server. Presently, it is located in `/Workgroup/PhotographyBackup/Emma Backup/`