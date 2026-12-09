# which-build · أي بناء مرجعي؟

<div dir="rtl">

**ملف VCF أو BED أو GFF/GTF وصل من غير ما حد يقول هو مبني على أنهي بناء مرجعي، ولو خلطته بملف تاني الإحداثيات هتقع في المكان الغلط من غير أي رسالة خطأ.**

الأداة دي بتقرا أسماء الكروموسومات وأطوالها من جوه الملف، وتقول لك البناء المرجعي (GRCh38 / GRCh37 / T2T-CHM13 / GRCm39 / GRCm38)، وشكل تسمية الكروموسومات، وهل ملفين ينفعوا مع بعض ولا لأ. كل حاجة بتشتغل جوه المتصفح: **مفيش أي ملف بيترفع لأي سيرفر**، ومفيش تسجيل ولا تركيب.

## جرّبه في 30 ثانية

افتح الرابط ده واضغط **Try the sample**:

**https://shenoudaemad.github.io/which-build/**

هتلاقي أربع ملفات من خط أنابيب حقيقي: VCF على GRCh37، وVCF تاني على GRCh38، وGTF على GRCh38، وملف أطوال على GRCh38. النتيجة فوراً:

| المقارنة | الحكم |
|---|---|
| `sample_grch37.vcf` مع `sample_grch38.gtf` | **بناء مختلف** — محتاج liftover |
| `sample_grch37.vcf` مع `sample_grch38_chr.vcf` | **بناء مختلف** — محتاج liftover |
| `sample_grch38.gtf` مع `sample_grch38.sizes` | سليم |
| `sample_grch38.gtf` مع `sample_grch38_chr.vcf` | **بناء واحد وتسمية مختلفة** — غيّر أسماء الكروموسومات في واحد منهم |

## بيقرا إيه

- **VCF**: سطور `##contig=<ID=...,length=...>` وسطر `##reference=`، وكمان أقصى إحداثي في البيانات.
- **GFF/GTF**: سطور `##sequence-region`، وأقصى إحداثي لكل تسلسل.
- **BED** وملفات الفواصل: أقصى إحداثي، وده اللي بيستبعد بناء معيّن لو الإحداثي أكبر من طول الكروموسوم فيه.
- **.fai** وملفات `*.chrom.sizes`: الأطوال المعلنة.
- **ترويسة SAM**: سطور `@SQ SN:.. LN:..`.

## بيتحقق من إيه

1. **البناء**: بيطابق الأطوال المعلنة مع أطوال كروموسومات خمسة أبنية مرجعية. المطابقة برقم الطول نفسه، مش بالتخمين من الأسماء.
2. **التسمية**: `chr1` (نمط UCSC) مقابل `1` (نمط Ensembl/NCBI)، وكمان `chrM` مقابل `MT`، والتسمية المختلطة جوه نفس الملف.
3. **الميتوكوندريا**: `chrM` بطول 16571 هي متسلسلة UCSC في hg19، و16569 هي متسلسلة Ensembl. الفرق ده لحاله بيكسر أدوات كتير.
4. **الإحداثيات الخارجة**: أي إحداثي أكبر من طول الكروموسوم في البناء المكتشف بيظهر كتحذير.
5. **التوافق**: مصفوفة لكل زوج ملفات: سليم / تسمية مختلفة / بناء مختلف / مش معروف.

## الحدود

- بيقرا أسماء وأطوال الكروموسومات بس. **مش بيتحقق من صحة المتغيرات**، ولا من الـ REF/ALT، ولا من ترتيب الملف.
- ملف من غير أطوال معلنة (زي BED عادي) بيقدر يستبعد أبنية معيّنة بالإحداثيات، لكنه **مش بيقدر يثبت** بناء. الأداة بتقول "مش معروف" بدل ما تخمّن.
- الأبنية المعروفة خمسة بس، من ملفات `*.chrom.sizes` بتاعة UCSC.
- الملفات المضغوطة (`.gz` و`.bgz` و`.bcf`) مش مدعومة لسه.
- الكروموسومات البديلة (alt / random / HLA) بتتعدّ لكن مش بتدخل في البصمة.

## المصادر

أطوال الكروموسومات مأخوذة من UCSC: [hg38](https://hgdownload.soe.ucsc.edu/goldenPath/hg38/bigZips/hg38.chrom.sizes) · [hg19](https://hgdownload.soe.ucsc.edu/goldenPath/hg19/bigZips/hg19.chrom.sizes) · [hs1](https://hgdownload.soe.ucsc.edu/goldenPath/hs1/bigZips/hs1.chrom.sizes) · [mm39](https://hgdownload.soe.ucsc.edu/goldenPath/mm39/bigZips/mm39.chrom.sizes) · [mm10](https://hgdownload.soe.ucsc.edu/goldenPath/mm10/bigZips/mm10.chrom.sizes)

الملفات اللي بترفعها مش بتخرج من المتصفح، والصفحة نفسها مفيهاش أي طلب شبكة بعد ما تتحمّل.

</div>

---

# which-build (English)

**A VCF, BED or GFF arrives with no statement of which reference build it is on, and mixing it with another file puts every coordinate in the wrong place without any error.**

Drop the files in and the page tells you the reference build (GRCh38, GRCh37, T2T-CHM13v2.0, GRCm39, GRCm38), the contig naming style, and whether two files can be used together. Everything runs in your browser: **no file is uploaded**, no account, no install.

## Try it in 30 seconds

Open **https://shenoudaemad.github.io/which-build/** and press **Try the sample**. Four files a real pipeline might hand you: a GRCh37 VCF, a GRCh38 VCF, a GRCh38 GTF and a GRCh38 `.sizes` file. The result appears immediately:

| Pair | Verdict |
|---|---|
| `sample_grch37.vcf` + `sample_grch38.gtf` | **build mismatch** — liftover needed |
| `sample_grch37.vcf` + `sample_grch38_chr.vcf` | **build mismatch** — liftover needed |
| `sample_grch38.gtf` + `sample_grch38.sizes` | ok |
| `sample_grch38.gtf` + `sample_grch38_chr.vcf` | **naming mismatch** — same build, rename one side |

![which-build showing a build mismatch between a GRCh37 VCF and a GRCh38 GTF](screenshot.png)

## What it reads

- **VCF**: `##contig=<ID=...,length=...>` and `##reference=` header lines, plus the largest position in the body.
- **GFF/GTF**: `##sequence-region` lines, plus the largest end coordinate per sequence.
- **BED and interval files**: largest coordinate per contig, which rules a build out when a position exceeds that build's contig length.
- **`.fai` and `*.chrom.sizes`**: the declared lengths.
- **SAM header**: `@SQ SN:.. LN:..` lines.

## What it checks

1. **Build**: declared lengths are matched against the contig lengths of five assemblies. The match is on the length values themselves, not on a guess from contig names.
2. **Naming**: `chr1` (UCSC style) versus `1` (Ensembl/NCBI style), `chrM` versus `MT`, and mixed naming inside one file.
3. **Mitochondria**: a `chrM` of 16571 is the UCSC hg19 sequence; 16569 is the Ensembl one. That two-base difference alone breaks a lot of pipelines.
4. **Positions past the end**: any coordinate larger than the contig length in the detected build is reported.
5. **Compatibility**: a verdict for every pair of files: ok, naming mismatch, build mismatch, or unknown.

## What it does not do

- It reads contig names and lengths only. It does **not** validate variants, REF/ALT alleles, or sort order.
- A file with no declared lengths (an ordinary BED) can only rule builds out from its coordinates; it cannot prove one. The tool says "unknown" instead of guessing.
- Only five assemblies are known, all from UCSC `*.chrom.sizes`.
- Compressed files (`.gz`, `.bgz`, `.bcf`) are not read yet.
- Alternative contigs (alt, random, HLA) are counted but left out of the fingerprint.

## Data

Contig lengths come from UCSC: [hg38](https://hgdownload.soe.ucsc.edu/goldenPath/hg38/bigZips/hg38.chrom.sizes) · [hg19](https://hgdownload.soe.ucsc.edu/goldenPath/hg19/bigZips/hg19.chrom.sizes) · [hs1](https://hgdownload.soe.ucsc.edu/goldenPath/hs1/bigZips/hs1.chrom.sizes) · [mm39](https://hgdownload.soe.ucsc.edu/goldenPath/mm39/bigZips/mm39.chrom.sizes) · [mm10](https://hgdownload.soe.ucsc.edu/goldenPath/mm10/bigZips/mm10.chrom.sizes)

Files you drop in never leave the browser, and the page makes no network request after it loads. The whole tool is one `index.html` with no build step and no dependencies.
