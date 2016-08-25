Here is an example of record linkage between two datasets. One dataset is the prefix of country names, whereas the second dataset is all countries. See `approxCountries` and `countries`, respectively below.

## TL; DR

See also [prefix linkage](https://github.com/zouzias/spark-lucenerdd/blob/master/scripts/recordLinkage/simpleExamples/linkageFuzzyExample.scala) or [fuzzy linkage](https://github.com/zouzias/spark-lucenerdd/blob/master/scripts/recordLinkage/simpleExamples/linkageFuzzyExample.scala)

Examples with "real-world" datasets are available below:

* [DBLP vs ACM](https://github.com/zouzias/spark-lucenerdd-examples/blob/master/src/main/scala/org/zouzias/spark/lucenerdd/examples/linkage/LinkageACMvsDBLP.scala)
* [DBLP vs Scholar](https://github.com/zouzias/spark-lucenerdd-examples/blob/master/src/main/scala/org/zouzias/spark/lucenerdd/examples/linkage/LinkageScholarvsDBLP.scala)
* [Amazon vs Google](https://github.com/zouzias/spark-lucenerdd-examples/blob/master/src/main/scala/org/zouzias/spark/lucenerdd/examples/linkage/LinkageGooglevsAmazon.scala)
* [Abt vs Buy](https://github.com/zouzias/spark-lucenerdd-examples/blob/master/src/main/scala/org/zouzias/spark/lucenerdd/examples/linkage/LinkageAbtvsBuy.scala)

To run all the above examples, you should provide the spark-csv jars. See `./spark-shell-csv.sh` script

### Example usage

We assume that you started `spark-shell` with spark-lucenerdd's assembly JAR loaded. 

First, define a set of prefixes for countries.

```
import org.apache.spark.rdd.RDD
val approxCountries = Array("gree", "germa", "spa", "ita")
val approxCountriesRDD: RDD[String] = sc.parallelize(approxCountries)
```

Second, load the list of all country names and instantiate a `LuceneRDD` object, which instantiates a Lucene index per Spark executor.

```
import scala.io.Source
import org.zouzias.spark.lucenerdd.implicits.LuceneRDDImplicits._
 import org.zouzias.spark.lucenerdd.LuceneRDD
val countries = sc.parallelize(Source.fromFile("src/test/resources/countries.txt").getLines()
      .map(_.toLowerCase()).toSeq)
val luceneRDD = LuceneRDD(countries)
```

Finally, there is one more input required for the record linkage, i.e., specify how to link the approxCountries with all countries. To do so, you require to define a function

```
val prefixLinker = (country: String) => {
      s"_1:${country}*"
    }
```

Now, to link the two above RDD's do:


```
val linked = luceneRDD.link(approxCountries, prefixLinker, 10)
```

where `linked` has type `RDD[(String, List[SparkScoreDoc])]`