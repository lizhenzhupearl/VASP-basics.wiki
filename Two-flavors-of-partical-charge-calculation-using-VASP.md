# There are two flavors of partial charge calculations (a.k.a [Band decomposed charge densities](https://www.vasp.at/wiki/index.php/Band_decomposed_charge_densities))

Think we'd like to plot the lone pair electron in CsPbX3 perovskites.

Way2 offers the chance for comparison between charge densities within the same energy range in different materials. 

## Way1 1: Select band and k point

1. Finish the band structure calculation, read the position of VBM (which is contributed by the lone pair electrons) by using [SUMO](https://smtg-ucl.github.io/sumo/sumo-bandplot.html). 
```
Valence band maximum:
  Energy: 1.714 eV
  k-point: [0.00, 0.00, 0.50]
  k-point location: A
  k-point indices: 99, 100, 101, 102, 711
  Band indices: 51
```

2. Redo band calculation, by setting LPARD=.TRUE.; IBAND = 51 (which band(s) you are interested in.); KPUSE = 99 (which kpoints(s) you are interested in.); [LSEPB](https://www.vasp.at/wiki/index.php/LSEPB)=.TRUE.; [LSEPK](https://www.vasp.at/wiki/index.php/LSEPK)=.TRUE.

3. Using [Vesta](https://jp-minerals.org/vesta/en/) to visulize.


## Way2 2: Select an energy range

1. Repeat Way1-1
2. Repeat way1-2, also set [EINT](https://www.vasp.at/wiki/index.php/EINT)= value1 value2(Ef), value1 is the offset + Ef. 


