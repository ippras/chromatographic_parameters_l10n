# Equivalent chain length

$$ECL(x) = n \times \frac{\log t'_{R, x} − \log t'_{R, z}}{\log t'_{R, z + n} − \log t'_{R, z}} + z \tag{1, 2, 3, 4}$$

$$ECL(x) = n \times \frac{t_{R, x} − t_{R, z}}{t_{R, z + n} − t_{R, z}} + z \tag{3, 4}$$

**где**:

- $t_R$ — абсолютное время удерживания искомого соединения $x$;
- $t_{R, z}$ — абсолютное время удерживания эталона, элюирующегося перед $x$;
- $t_{R, z + n}$ — абсолютное время удерживания эталона, элюирующегося после $x$;
- $t_R'$ — исправленное время удерживания искомого соединения $x$;
- $t_{R, z}'$ — исправленное время удерживания эталона, элюирующегося перед $x$;
- $t_{R, z + n}'$ — исправленное время удерживания эталона, элюирующегося после $x$;
- $z$ — число атомов углерода в эталоне, элюирующемся перед $x$;
- $n$ — разница в атомах углерода между двумя эталонами.

> [!NOTE]
> Для максимальной точности рекомендуется, чтобы $n$ было равно единице.

## Abbreviations

- ECL

## Description

Equivalent chain length (ECL) is a metric used primarily in gas chromatography (GC) for analysis of fatty acid methyl esters (FAME). The ECL system uses the saturated straight chain FAMEs as reference compounds and the ECL value of the references are by definition equal to the number of carbons in the saturated fatty acid chain. 

The equivalent chain length (equivalent chain length relative to saturated, straight chain fatty acid methyl esters) is based on the relative retention time among saturated fatty acids.

Equivalent Chain Length (or Equivalent Carbon Number) is a metric used primarily in gas chromatography (GC) to identify unknown lipid compounds, such as fatty acids. It compares the retention time of an unknown substance against a scale of known, straight-chain saturated hydrocarbons

## References

1. [Miwa et al., 1960](https://doi.org/10.1021%2Fac50153a010 "Gas chromatographic characterization of fatty acids.Identification constants for mono- and dicarboxylic methyl esters")
2. [Woodford et al., 1960](https://doi.org/10.1016/s0022-2275(20)39082-9 "Gas-liquid chromatography of fatty acid methyl esters: the “carbon-number” as a parameter for comparison of columns")
3. [van Den Dool et al., 1963](https://doi.org/10.1016/S0021-9673(01)80947-X "A generalization of the retention index system including linear temperature programmed gas—liquid partition chromatography")
4. [Mjøs, 2006](https://doi.org/10.1016/j.chroma.2006.04.067 "Prediction of equivalent chain lengths from two-dimensional fatty acid retention indices")