
[Compilation docs](https://github.com/leifdenby/monc/blob/monc-arc4-casim-socrates/doc/ARC4.md)

# Additions to docs 

I've added in some extra tools to make this smoother

```bash
# load cemac modules
. /nobackup/cemac/cemac.sh
# Note default svn does not work
module switch intel gnu/8.3.0
module load fftw netcdf hdf5 fcm
module load svn 
module load rose
module load mosrs
. mosrs-setup-gpg-agent
```

now can run fcm make command from docs

# QuickStart

Once monc built the submission script `utils/arc/submonc.sge`

`qsub submonc.sge` will run the staka expermiment

there's a whole host of test experiments `testcases`

* course_examples
 * bomex
* drybl
* ideal_squall
* kidtestcase 
* radiative_convective_equilibrium 
* shallow_convection
* stable
* stratus
* tank_experiments
* transition




