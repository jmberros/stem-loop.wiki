## Cheatsheet

Download stockholms, build models, enqueue their calibration:

`cat accession-codes | download-stockholms.rb | cmbuild.rb | cmcalibrate-enueque --cpu=1`

Search the calibrated models in every FASTA found in that directory:

`cmsearch.rb` or `cmsearch.rb --max`

Generate a CSV with the results:

`cat *.tbl | grep ! | awk '{ s=""; for (i=1; i<=17; i++) s=s $i ","; print s }' > all-results.csv`

## Install requirements

To get `stem-loop` to work you will need to install:

* Ruby (google `rbenv`) and these rubygems:
  * `mustache`
  * `colorize`
  * `pry-debugger` if you want to debug
* Python 2.x with:
  * Numpy: `sudo apt-get install numpy`
  * (Biopython)[http://biopython.org/wiki/Download]
