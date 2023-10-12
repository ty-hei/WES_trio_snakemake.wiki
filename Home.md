Welcome to the WES_trio_snakemake wiki!

# 简介

本流程适用于分析三人家系(Trios)的全外显子短读测序序列,发现可能的致病变异,由[Snakemake](https://snakemake.readthedocs.io/en/stable/)组织构建

## 输入文件
所有的输入文件路径包含在config.yaml文件中.

## 依赖项
- fastqc
- fastp
- bwa
- samtools
- gatk-4.4.0.0
- annovar
- DenovoCNN
- perl
- in-house perl script

## 快速运行
repo克隆到本地后,配置config文件和snakemake环境后
```bash 
snakemake --cores 24 --use-conda
```
分配`8`个以上的核心较为合适,多于`48`个核心可能不会带来显著的性能提升,核心数主要影响Reads的组装.

### Run on HPC or PBS···
请在登录节点预先配置好流程需要的conda环境
```bash
snakemake --cores 2 --use-conda --conda-create-envs-only
```

## Possible Error
当使用重复或者过小的数据集运行此流程时,DenovoCNN可能不会得到结果并不创建输出文件,导致snakemake找不到`rule DenovoCNN`的输出文件,请手动创建该文件并重新运行流程.
