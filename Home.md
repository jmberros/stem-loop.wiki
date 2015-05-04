## Cheatsheet

Download stockholms, build models, enqueue their calibration:

```bash
cat accession-codes | download-stockholms.rb | cmbuild.rb | cmcalibrate-enqueue.rb --cpu=1
```

After the calibration is over, you can use the calibrated models to search every FASTA in that directory:

`cmsearch.rb` or `cmsearch.rb --max`

Generate a CSV with the results:

```bash
cat *.tbl | grep ! | awk '{ s=""; for (i=1; i<=17; i++) s=s $i ","; print s }' > all-results.csv
```

Quickly read the results (hit `q` to exit `less` when you're done):

```bash
column -s, -t < all-results.csv | less -N -S
```

## Install requirements

To get `stem-loop` to work you need:

* Ruby (use [rbenv](https://github.com/sstephenson/rbenv)) and these rubygems:
  * `mustache`
  * `colorize`
  * `pry-debugger` if you want to debug
* Python 2.x with [Biopython](http://biopython.org/wiki/Download) and its dependencies.
* For the commands to work as shown in the tutorial, you should add the `/bin` directory of this repo to your PATH.
