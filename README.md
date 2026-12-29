Last updated: 2026-12-02

# مكتبة deap للغة APL

الخوارزميات التطورية. كلمات عربية للغة APL تلف حزمة Python الحقيقية `deap`.

## التثبيت

```
عمار مكتبة تحميل deap
```

أو من داخل مشروعك:

```apl
استورد deap
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `deap`، فلازم تكون متسطبة:

```
pip install deap
```

## الكلمات اللي بتضيفها

**225 عنصراً عربياً** (الدوال: 225، الثوابت: 0).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `دييب_أساس_تولبوكس` | `deap.base.Toolbox` | دالة |
| `دييب_أساس_تولبوكس_ديكورات` | `deap.base.Toolbox.decorate` | دالة |
| `دييب_أساس_تولبوكس_ريجيستير` | `deap.base.Toolbox.register` | دالة |
| `دييب_أساس_تولبوكس_ونريجيستير` | `deap.base.Toolbox.unregister` | دالة |
| `دييب_أساس_فيتنيس` | `deap.base.Fitness` | دالة |
| `دييب_أساس_فيتنيس_جلب_قيم` | `deap.base.Fitness.getValues` | دالة |
| `دييب_أساس_فيتنيس_دوميناتيس` | `deap.base.Fitness.dominates` | دالة |
| `دييب_أساس_فيتنيس_ديل_قيم` | `deap.base.Fitness.delValues` | دالة |
| `دييب_أساس_فيتنيس_ضبط_قيم` | `deap.base.Fitness.setValues` | دالة |
| `دييب_أساس_كونسترينيد_فيتنيس` | `deap.base.ConstrainedFitness` | دالة |
| `دييب_أساس_كونسترينيد_فيتنيس_دوميناتيس` | `deap.base.ConstrainedFitness.dominates` | دالة |
| `دييب_الجوريثمس_فار_اند` | `deap.algorithms.varAnd` | دالة |
| `دييب_الجوريثمس_فار_ور` | `deap.algorithms.varOr` | دالة |
| `دييب_الجوريثمس_ي_جينيرات_حدّث` | `deap.algorithms.eaGenerateUpdate` | دالة |
| `دييب_الجوريثمس_ي_سيمبل` | `deap.algorithms.eaSimple` | دالة |
| `دييب_الجوريثمس_ي_مو_زائد_لامبدا` | `deap.algorithms.eaMuPlusLambda` | دالة |
| `دييب_الجوريثمس_ي_مو_فاصلة_لامبدا` | `deap.algorithms.eaMuCommaLambda` | دالة |
| `دييب_بينتشماركس_اكلي` | `deap.benchmarks.ackley` | دالة |
| `دييب_بينتشماركس_بلان` | `deap.benchmarks.plane` | دالة |
| `دييب_بينتشماركس_بولوني` | `deap.benchmarks.poloni` | دالة |
| `دييب_بينتشماركس_بوهاتشيفسكي` | `deap.benchmarks.bohachevsky` | دالة |
| `دييب_بينتشماركس_بيناري_بين_2_عشري` | `deap.benchmarks.binary.bin2float` | دالة |
| `دييب_بينتشماركس_بيناري_تراب` | `deap.benchmarks.binary.trap` | دالة |
| `دييب_بينتشماركس_بيناري_تشوانج_ف_1` | `deap.benchmarks.binary.chuang_f1` | دالة |
| `دييب_بينتشماركس_بيناري_تشوانج_ف_2` | `deap.benchmarks.binary.chuang_f2` | دالة |
| `دييب_بينتشماركس_بيناري_تشوانج_ف_3` | `deap.benchmarks.binary.chuang_f3` | دالة |
| `دييب_بينتشماركس_بيناري_رويال_رود_1` | `deap.benchmarks.binary.royal_road1` | دالة |
| `دييب_بينتشماركس_بيناري_رويال_رود_2` | `deap.benchmarks.binary.royal_road2` | دالة |
| `دييب_بينتشماركس_بيناري_ينف_تراب` | `deap.benchmarks.binary.inv_trap` | دالة |
| `دييب_بينتشماركس_تولس_باوند` | `deap.benchmarks.tools.bound` | دالة |
| `دييب_بينتشماركس_تولس_ترانسلات` | `deap.benchmarks.tools.translate` | دالة |
| `دييب_بينتشماركس_تولس_ترانسلات_ترانسلات` | `deap.benchmarks.tools.translate.translate` | دالة |
| `دييب_بينتشماركس_تولس_دوّر` | `deap.benchmarks.tools.rotate` | دالة |
| `دييب_بينتشماركس_تولس_دوّر_دوّر` | `deap.benchmarks.tools.rotate.rotate` | دالة |
| `دييب_بينتشماركس_تولس_ديفيرسيتي` | `deap.benchmarks.tools.diversity` | دالة |
| `دييب_بينتشماركس_تولس_سكال` | `deap.benchmarks.tools.scale` | دالة |
| `دييب_بينتشماركس_تولس_سكال_سكال` | `deap.benchmarks.tools.scale.scale` | دالة |
| `دييب_بينتشماركس_تولس_كونفيرجينك` | `deap.benchmarks.tools.convergence` | دالة |
| `دييب_بينتشماركس_تولس_نويس` | `deap.benchmarks.tools.noise` | دالة |
| `دييب_بينتشماركس_تولس_نويس_نويس` | `deap.benchmarks.tools.noise.noise` | دالة |
| `دييب_بينتشماركس_تولس_هيبيرفولوم` | `deap.benchmarks.tools.hypervolume` | دالة |
| `دييب_بينتشماركس_تولس_يجد` | `deap.benchmarks.tools.igd` | دالة |
| `دييب_بينتشماركس_جب_راتيونال_كثير_حدود` | `deap.benchmarks.gp.rational_polynomial` | دالة |
| `دييب_بينتشماركس_جب_راتيونال_كثير_حدود_2` | `deap.benchmarks.gp.rational_polynomial2` | دالة |
| `دييب_بينتشماركس_جب_ريبل` | `deap.benchmarks.gp.ripple` | دالة |
| `دييب_بينتشماركس_جب_سالوستويكز_1_د` | `deap.benchmarks.gp.salustowicz_1d` | دالة |
| `دييب_بينتشماركس_جب_سالوستويكز_2_د` | `deap.benchmarks.gp.salustowicz_2d` | دالة |
| `دييب_بينتشماركس_جب_سين_كوس` | `deap.benchmarks.gp.sin_cos` | دالة |
| `دييب_بينتشماركس_جب_كوتانتشيك` | `deap.benchmarks.gp.kotanchek` | دالة |
| `دييب_بينتشماركس_جب_ونورابيد_بال` | `deap.benchmarks.gp.unwrapped_ball` | دالة |
| `دييب_بينتشماركس_جريوانك` | `deap.benchmarks.griewank` | دالة |
| `دييب_بينتشماركس_دتلز_1` | `deap.benchmarks.dtlz1` | دالة |
| `دييب_بينتشماركس_دتلز_2` | `deap.benchmarks.dtlz2` | دالة |
| `دييب_بينتشماركس_دتلز_3` | `deap.benchmarks.dtlz3` | دالة |
| `دييب_بينتشماركس_دتلز_4` | `deap.benchmarks.dtlz4` | دالة |
| `دييب_بينتشماركس_دتلز_5` | `deap.benchmarks.dtlz5` | دالة |
| `دييب_بينتشماركس_دتلز_6` | `deap.benchmarks.dtlz6` | دالة |
| `دييب_بينتشماركس_دتلز_7` | `deap.benchmarks.dtlz7` | دالة |
| `دييب_بينتشماركس_دينت` | `deap.benchmarks.dent` | دالة |
| `دييب_بينتشماركس_راستريجين` | `deap.benchmarks.rastrigin` | دالة |
| `دييب_بينتشماركس_راستريجين_سكاليد` | `deap.benchmarks.rastrigin_scaled` | دالة |
| `دييب_بينتشماركس_راستريجين_سكيو` | `deap.benchmarks.rastrigin_skew` | دالة |
| `دييب_بينتشماركس_راند` | `deap.benchmarks.rand` | دالة |
| `دييب_بينتشماركس_روسينبروك` | `deap.benchmarks.rosenbrock` | دالة |
| `دييب_بينتشماركس_زدت_1` | `deap.benchmarks.zdt1` | دالة |
| `دييب_بينتشماركس_زدت_2` | `deap.benchmarks.zdt2` | دالة |
| `دييب_بينتشماركس_زدت_3` | `deap.benchmarks.zdt3` | دالة |
| `دييب_بينتشماركس_زدت_4` | `deap.benchmarks.zdt4` | دالة |
| `دييب_بينتشماركس_زدت_6` | `deap.benchmarks.zdt6` | دالة |
| `دييب_بينتشماركس_ستشافير` | `deap.benchmarks.schaffer` | دالة |
| `دييب_بينتشماركس_ستشافير_مو` | `deap.benchmarks.schaffer_mo` | دالة |
| `دييب_بينتشماركس_ستشويفيل` | `deap.benchmarks.schwefel` | دالة |
| `دييب_بينتشماركس_سفير` | `deap.benchmarks.sphere` | دالة |
| `دييب_بينتشماركس_سيجار` | `deap.benchmarks.cigar` | دالة |
| `دييب_بينتشماركس_شيكيل` | `deap.benchmarks.shekel` | دالة |
| `دييب_بينتشماركس_فونسيكا` | `deap.benchmarks.fonseca` | دالة |
| `دييب_بينتشماركس_كورساو` | `deap.benchmarks.kursawe` | دالة |
| `دييب_بينتشماركس_موفينجبيكس_ديفيرسيتي` | `deap.benchmarks.movingpeaks.diversity` | دالة |
| `دييب_بينتشماركس_موفينجبيكس_سفير` | `deap.benchmarks.movingpeaks.sphere` | دالة |
| `دييب_بينتشماركس_موفينجبيكس_فونكتيون_1` | `deap.benchmarks.movingpeaks.function1` | دالة |
| `دييب_بينتشماركس_موفينجبيكس_كون` | `deap.benchmarks.movingpeaks.cone` | دالة |
| `دييب_بينتشماركس_موفينجبيكس_موفينج_بيكس` | `deap.benchmarks.movingpeaks.MovingPeaks` | دالة |
| `دييب_بينتشماركس_موفينجبيكس_موفينج_بيكس_تشانج_بيكس` | `deap.benchmarks.movingpeaks.MovingPeaks.changePeaks` | دالة |
| `دييب_بينتشماركس_موفينجبيكس_موفينج_بيكس_جلوبال_ماكسيموم` | `deap.benchmarks.movingpeaks.MovingPeaks.globalMaximum` | دالة |
| `دييب_بينتشماركس_موفينجبيكس_موفينج_بيكس_كورينت_خطأ` | `deap.benchmarks.movingpeaks.MovingPeaks.currentError` | دالة |
| `دييب_بينتشماركس_موفينجبيكس_موفينج_بيكس_ماكسيمومس` | `deap.benchmarks.movingpeaks.MovingPeaks.maximums` | دالة |
| `دييب_بينتشماركس_موفينجبيكس_موفينج_بيكس_وفلين_خطأ` | `deap.benchmarks.movingpeaks.MovingPeaks.offlineError` | دالة |
| `دييب_بينتشماركس_ه_1` | `deap.benchmarks.h1` | دالة |
| `دييب_بينتشماركس_هيميلبلاو` | `deap.benchmarks.himmelblau` | دالة |
| `دييب_تولس_سوبورت_إحصاءات` | `deap.tools.support.Statistics` | دالة |
| `دييب_تولس_سوبورت_إحصاءات_ريجيستير` | `deap.tools.support.Statistics.register` | دالة |
| `دييب_تولس_سوبورت_إحصاءات_كومبيل` | `deap.tools.support.Statistics.compile` | دالة |
| `دييب_تولس_سوبورت_باريتو_فرونت` | `deap.tools.support.ParetoFront` | دالة |
| `دييب_تولس_سوبورت_باريتو_فرونت_حدّث` | `deap.tools.support.ParetoFront.update` | دالة |
| `دييب_تولس_سوبورت_لوجبوك` | `deap.tools.support.Logbook` | دالة |
| `دييب_تولس_سوبورت_لوجبوك_اسحب` | `deap.tools.support.Logbook.pop` | دالة |
| `دييب_تولس_سوبورت_لوجبوك_ريكورد` | `deap.tools.support.Logbook.record` | دالة |
| `دييب_تولس_سوبورت_لوجبوك_سيليكت` | `deap.tools.support.Logbook.select` | دالة |
| `دييب_تولس_سوبورت_مولتي_إحصاءات` | `deap.tools.support.MultiStatistics` | دالة |
| `دييب_تولس_سوبورت_مولتي_إحصاءات_ريجيستير` | `deap.tools.support.MultiStatistics.register` | دالة |
| `دييب_تولس_سوبورت_مولتي_إحصاءات_كومبيل` | `deap.tools.support.MultiStatistics.compile` | دالة |
| `دييب_تولس_سوبورت_هال_من_فام` | `deap.tools.support.HallOfFame` | دالة |
| `دييب_تولس_سوبورت_هال_من_فام_أدرج` | `deap.tools.support.HallOfFame.insert` | دالة |
| `دييب_تولس_سوبورت_هال_من_فام_احذف` | `deap.tools.support.HallOfFame.remove` | دالة |
| `دييب_تولس_سوبورت_هال_من_فام_امسح` | `deap.tools.support.HallOfFame.clear` | دالة |
| `دييب_تولس_سوبورت_هال_من_فام_حدّث` | `deap.tools.support.HallOfFame.update` | دالة |
| `دييب_تولس_سوبورت_هيستوري` | `deap.tools.support.History` | دالة |
| `دييب_تولس_سوبورت_هيستوري_جلب_جينيلوجي` | `deap.tools.support.History.getGenealogy` | دالة |
| `دييب_تولس_سوبورت_هيستوري_حدّث` | `deap.tools.support.History.update` | دالة |
| `دييب_تولس_سوبورت_يدينتيتي` | `deap.tools.support.identity` | دالة |
| `دييب_تولس_سيليكتيون_سيل_اوتوماتيك_يبسيلون_ليكسيكاس` | `deap.tools.selection.selAutomaticEpsilonLexicase` | دالة |
| `دييب_تولس_سيليكتيون_سيل_بيست` | `deap.tools.selection.selBest` | دالة |
| `دييب_تولس_سيليكتيون_سيل_تاورنامينت` | `deap.tools.selection.selTournament` | دالة |
| `دييب_تولس_سيليكتيون_سيل_داوبل_تاورنامينت` | `deap.tools.selection.selDoubleTournament` | دالة |
| `دييب_تولس_سيليكتيون_سيل_راوليت` | `deap.tools.selection.selRoulette` | دالة |
| `دييب_تولس_سيليكتيون_سيل_ستوتشاستيك_ونيفيرسال_سامبلينج` | `deap.tools.selection.selStochasticUniversalSampling` | دالة |
| `دييب_تولس_سيليكتيون_سيل_عشوائي` | `deap.tools.selection.selRandom` | دالة |
| `دييب_تولس_سيليكتيون_سيل_ليكسيكاس` | `deap.tools.selection.selLexicase` | دالة |
| `دييب_تولس_سيليكتيون_سيل_ورست` | `deap.tools.selection.selWorst` | دالة |
| `دييب_تولس_سيليكتيون_سيل_يبسيلون_ليكسيكاس` | `deap.tools.selection.selEpsilonLexicase` | دالة |
| `دييب_تولس_كروسوفير_كس_ES_بليند` | `deap.tools.crossover.cxESBlend` | دالة |
| `دييب_تولس_كروسوفير_كس_ES_تو_بوينت` | `deap.tools.crossover.cxESTwoPoint` | دالة |
| `دييب_تولس_كروسوفير_كس_ES_تو_بوينتس` | `deap.tools.crossover.cxESTwoPoints` | دالة |
| `دييب_تولس_كروسوفير_كس_بارتيالي_ماتشيد` | `deap.tools.crossover.cxPartialyMatched` | دالة |
| `دييب_تولس_كروسوفير_كس_بليند` | `deap.tools.crossover.cxBlend` | دالة |
| `دييب_تولس_كروسوفير_كس_تو_بوينت` | `deap.tools.crossover.cxTwoPoint` | دالة |
| `دييب_تولس_كروسوفير_كس_تو_بوينتس` | `deap.tools.crossover.cxTwoPoints` | دالة |
| `دييب_تولس_كروسوفير_كس_سيمولاتيد_بيناري` | `deap.tools.crossover.cxSimulatedBinary` | دالة |
| `دييب_تولس_كروسوفير_كس_سيمولاتيد_بيناري_باونديد` | `deap.tools.crossover.cxSimulatedBinaryBounded` | دالة |
| `دييب_تولس_كروسوفير_كس_ميسي_واحد_بوينت` | `deap.tools.crossover.cxMessyOnePoint` | دالة |
| `دييب_تولس_كروسوفير_كس_واحد_بوينت` | `deap.tools.crossover.cxOnePoint` | دالة |
| `دييب_تولس_كروسوفير_كس_ورديريد` | `deap.tools.crossover.cxOrdered` | دالة |
| `دييب_تولس_كروسوفير_كس_ونيفورم` | `deap.tools.crossover.cxUniform` | دالة |
| `دييب_تولس_كروسوفير_كس_ونيفورم_بارتيالي_ماتشيد` | `deap.tools.crossover.cxUniformPartialyMatched` | دالة |
| `دييب_تولس_كونسترينت_فرق_بينالتي` | `deap.tools.constraint.DeltaPenalty` | دالة |
| `دييب_تولس_كونسترينت_كلوسيست_فاليد_بينالتي` | `deap.tools.constraint.ClosestValidPenalty` | دالة |
| `دييب_تولس_موتاتيون_موت_ES_سجل_نورمال` | `deap.tools.mutation.mutESLogNormal` | دالة |
| `دييب_تولس_موتاتيون_موت_جاوسيان` | `deap.tools.mutation.mutGaussian` | دالة |
| `دييب_تولس_موتاتيون_موت_شوفل_ينديكسيس` | `deap.tools.mutation.mutShuffleIndexes` | دالة |
| `دييب_تولس_موتاتيون_موت_فليب_بيت` | `deap.tools.mutation.mutFlipBit` | دالة |
| `دييب_تولس_موتاتيون_موت_كثير_حدود_باونديد` | `deap.tools.mutation.mutPolynomialBounded` | دالة |
| `دييب_تولس_موتاتيون_موت_ونيفورم_صحيح` | `deap.tools.mutation.mutUniformInt` | دالة |
| `دييب_تولس_موتاتيون_موت_ينفيرسيون` | `deap.tools.mutation.mutInversion` | دالة |
| `دييب_تولس_ميجراتيون_ميج_رينج` | `deap.tools.migration.migRing` | دالة |
| `دييب_تولس_يمو_NSGA_3_ميموري` | `deap.tools.emo.NSGA3Memory` | دالة |
| `دييب_تولس_يمو_اسوسيات_إلى_نيتش` | `deap.tools.emo.associate_to_niche` | دالة |
| `دييب_تولس_يمو_اسيجن_كرودينج_ديست` | `deap.tools.emo.assignCrowdingDist` | دالة |
| `دييب_تولس_يمو_جد_يكستريم_بوينتس` | `deap.tools.emo.find_extreme_points` | دالة |
| `دييب_تولس_يمو_جد_ينتيرسيبتس` | `deap.tools.emo.find_intercepts` | دالة |
| `دييب_تولس_يمو_رتّب_ND_هيلبير_A` | `deap.tools.emo.sortNDHelperA` | دالة |
| `دييب_تولس_يمو_رتّب_ND_هيلبير_B` | `deap.tools.emo.sortNDHelperB` | دالة |
| `دييب_تولس_يمو_رتّب_سجل_نوندوميناتيد` | `deap.tools.emo.sortLogNondominated` | دالة |
| `دييب_تولس_يمو_رتّب_نوندوميناتيد` | `deap.tools.emo.sortNondominated` | دالة |
| `دييب_تولس_يمو_سويب_A` | `deap.tools.emo.sweepA` | دالة |
| `دييب_تولس_يمو_سويب_B` | `deap.tools.emo.sweepB` | دالة |
| `دييب_تولس_يمو_سيل_NSGA_2` | `deap.tools.emo.selNSGA2` | دالة |
| `دييب_تولس_يمو_سيل_NSGA_3` | `deap.tools.emo.selNSGA3` | دالة |
| `دييب_تولس_يمو_سيل_NSGA_3_ويث_ميموري` | `deap.tools.emo.selNSGA3WithMemory` | دالة |
| `دييب_تولس_يمو_سيل_SPEA_2` | `deap.tools.emo.selSPEA2` | دالة |
| `دييب_تولس_يمو_سيل_تاورنامينت_DCD` | `deap.tools.emo.selTournamentDCD` | دالة |
| `دييب_تولس_يمو_قسّم_A` | `deap.tools.emo.splitA` | دالة |
| `دييب_تولس_يمو_قسّم_B` | `deap.tools.emo.splitB` | دالة |
| `دييب_تولس_يمو_نيتشينج` | `deap.tools.emo.niching` | دالة |
| `دييب_تولس_يمو_هل_دوميناتيد` | `deap.tools.emo.isDominated` | دالة |
| `دييب_تولس_يمو_وسيط` | `deap.tools.emo.median` | دالة |
| `دييب_تولس_يمو_ونيفورم_ريفيرينك_بوينتس` | `deap.tools.emo.uniform_reference_points` | دالة |
| `دييب_تولس_يمو_يدينتيتي` | `deap.tools.emo.identity` | دالة |
| `دييب_تولس_ينديكاتور_هيبيرفولوم` | `deap.tools.indicator.hypervolume` | دالة |
| `دييب_تولس_ينيت_ينيت_دورة` | `deap.tools.init.initCycle` | دالة |
| `دييب_تولس_ينيت_ينيت_كرر` | `deap.tools.init.initIterate` | دالة |
| `دييب_تولس_ينيت_ينيت_كرر_2` | `deap.tools.init.initRepeat` | دالة |
| `دييب_جب_بريميتيف` | `deap.gp.Primitive` | دالة |
| `دييب_جب_بريميتيف_تري` | `deap.gp.PrimitiveTree` | دالة |
| `دييب_جب_بريميتيف_تري_سيرتش_سوبتري` | `deap.gp.PrimitiveTree.searchSubtree` | دالة |
| `دييب_جب_بريميتيف_تري_فروم_نص` | `deap.gp.PrimitiveTree.from_string` | دالة |
| `دييب_جب_بريميتيف_ضبط` | `deap.gp.PrimitiveSet` | دالة |
| `دييب_جب_بريميتيف_ضبط_أضف_بريميتيف` | `deap.gp.PrimitiveSet.addPrimitive` | دالة |
| `دييب_جب_بريميتيف_ضبط_أضف_تيرمينال` | `deap.gp.PrimitiveSet.addTerminal` | دالة |
| `دييب_جب_بريميتيف_ضبط_أضف_يفيميرال_كونستانت` | `deap.gp.PrimitiveSet.addEphemeralConstant` | دالة |
| `دييب_جب_بريميتيف_ضبط_تيبيد` | `deap.gp.PrimitiveSetTyped` | دالة |
| `دييب_جب_بريميتيف_ضبط_تيبيد_أضف_ADF` | `deap.gp.PrimitiveSetTyped.addADF` | دالة |
| `دييب_جب_بريميتيف_ضبط_تيبيد_أضف_بريميتيف` | `deap.gp.PrimitiveSetTyped.addPrimitive` | دالة |
| `دييب_جب_بريميتيف_ضبط_تيبيد_أضف_تيرمينال` | `deap.gp.PrimitiveSetTyped.addTerminal` | دالة |
| `دييب_جب_بريميتيف_ضبط_تيبيد_أضف_يفيميرال_كونستانت` | `deap.gp.PrimitiveSetTyped.addEphemeralConstant` | دالة |
| `دييب_جب_بريميتيف_ضبط_تيبيد_رينام_ارجومينتس` | `deap.gp.PrimitiveSetTyped.renameArguments` | دالة |
| `دييب_جب_بريميتيف_فورمات` | `deap.gp.Primitive.format` | دالة |
| `دييب_جب_تيرمينال` | `deap.gp.Terminal` | دالة |
| `دييب_جب_تيرمينال_فورمات` | `deap.gp.Terminal.format` | دالة |
| `دييب_جب_جراف` | `deap.gp.graph` | دالة |
| `دييب_جب_جين_جرو` | `deap.gp.genGrow` | دالة |
| `دييب_جب_جين_رامبيد` | `deap.gp.genRamped` | دالة |
| `دييب_جب_جين_فول` | `deap.gp.genFull` | دالة |
| `دييب_جب_جين_هالف_اند_هالف` | `deap.gp.genHalfAndHalf` | دالة |
| `دييب_جب_جينيرات` | `deap.gp.generate` | دالة |
| `دييب_جب_ستاتيك_حد` | `deap.gp.staticLimit` | دالة |
| `دييب_جب_كس_سيمانتيك` | `deap.gp.cxSemantic` | دالة |
| `دييب_جب_كس_واحد_بوينت` | `deap.gp.cxOnePoint` | دالة |
| `دييب_جب_كس_واحد_بوينت_ليف_بياسيد` | `deap.gp.cxOnePointLeafBiased` | دالة |
| `دييب_جب_كومبيل` | `deap.gp.compile` | دالة |
| `دييب_جب_كومبيل_ADF` | `deap.gp.compileADF` | دالة |
| `دييب_جب_موت_أدرج` | `deap.gp.mutInsert` | دالة |
| `دييب_جب_موت_سيمانتيك` | `deap.gp.mutSemantic` | دالة |
| `دييب_جب_موت_شرينك` | `deap.gp.mutShrink` | دالة |
| `دييب_جب_موت_نود_ريبلاسيمينت` | `deap.gp.mutNodeReplacement` | دالة |
| `دييب_جب_موت_ونيفورم` | `deap.gp.mutUniform` | دالة |
| `دييب_جب_موت_يفيميرال` | `deap.gp.mutEphemeral` | دالة |
| `دييب_جب_ميتا_يفيميرال` | `deap.gp.MetaEphemeral` | دالة |
| `دييب_جب_هارم` | `deap.gp.harm` | دالة |
| `دييب_كريتور_إنشاء` | `deap.creator.create` | دالة |
| `دييب_كريتور_ميتا_إنشاء` | `deap.creator.meta_create` | دالة |
| `دييب_كريتور_ميتا_كريتور` | `deap.creator.MetaCreator` | دالة |
| `دييب_كما_ستراتيجي` | `deap.cma.Strategy` | دالة |
| `دييب_كما_ستراتيجي_اكتيف_واحد_زائد_لامبدا` | `deap.cma.StrategyActiveOnePlusLambda` | دالة |
| `دييب_كما_ستراتيجي_اكتيف_واحد_زائد_لامبدا_جينيرات` | `deap.cma.StrategyActiveOnePlusLambda.generate` | دالة |
| `دييب_كما_ستراتيجي_اكتيف_واحد_زائد_لامبدا_حدّث` | `deap.cma.StrategyActiveOnePlusLambda.update` | دالة |
| `دييب_كما_ستراتيجي_جينيرات` | `deap.cma.Strategy.generate` | دالة |
| `دييب_كما_ستراتيجي_حدّث` | `deap.cma.Strategy.update` | دالة |
| `دييب_كما_ستراتيجي_كومبوت_بارامس` | `deap.cma.Strategy.computeParams` | دالة |
| `دييب_كما_ستراتيجي_مولتي_وبجيكتيف` | `deap.cma.StrategyMultiObjective` | دالة |
| `دييب_كما_ستراتيجي_مولتي_وبجيكتيف_جينيرات` | `deap.cma.StrategyMultiObjective.generate` | دالة |
| `دييب_كما_ستراتيجي_مولتي_وبجيكتيف_حدّث` | `deap.cma.StrategyMultiObjective.update` | دالة |
| `دييب_كما_ستراتيجي_واحد_زائد_لامبدا` | `deap.cma.StrategyOnePlusLambda` | دالة |
| `دييب_كما_ستراتيجي_واحد_زائد_لامبدا_جينيرات` | `deap.cma.StrategyOnePlusLambda.generate` | دالة |
| `دييب_كما_ستراتيجي_واحد_زائد_لامبدا_حدّث` | `deap.cma.StrategyOnePlusLambda.update` | دالة |
| `دييب_كما_ستراتيجي_واحد_زائد_لامبدا_كومبوت_بارامس` | `deap.cma.StrategyOnePlusLambda.computeParams` | دالة |
