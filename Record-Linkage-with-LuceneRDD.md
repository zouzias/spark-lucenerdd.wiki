Examples using LuceneRDD

Start spark-shell with spark-lucenerdd's assembly JAR loaded. 

Then, define a set of prefixes for countries.

```
import org.apache.spark.rdd.RDD
val leftCountries = Array("gree", "germa", "spa", "ita")
val leftCountriesRDD: RDD[String] = sc.parallelize(leftCountries)
```

Load the list of all county names and instantiate a `LuceneRDD`

```
import scala.io.Source
import org.zouzias.spark.lucenerdd.implicits.LuceneRDDImplicits._
 import org.zouzias.spark.lucenerdd.LuceneRDD
val countries = sc.parallelize(Source.fromFile("src/test/resources/countries.txt").getLines()
      .map(_.toLowerCase()).toSeq)
val luceneRDD = LuceneRDD(countries)
```


Finally, there is one more input before performing the record linkage, i.e., specify how to link the leftCountries with countries. To do so, you require to define a function

```
def prefixLinker(country: String): String = {
      s"_1:${country}*"
    }
```

Now, to link the two above RDD's do:



```
val linked = luceneRDD.link(leftCountriesRDD, prefixLinker, 10)
```

where `linked` has type `RDD[(String, List[SparkScoreDoc])]`