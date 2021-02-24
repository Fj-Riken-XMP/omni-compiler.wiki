富岳のログインノードで、富士通コンパイラ(クロスコンパイル)・富士通MPIを使用してomni-compilerをビルドする方法。

1. omni-compilerのソースを取得
```
git clone --recursive https://github.com/Fj-Riken-XMP/omni-compiler.git
cd omni-compiler
```

2. Java環境のロード
```
spack load openjdk %gcc
```

3. configureの実行
```
./configure --target=Fugaku-linux-gnu --with-libxml2=`spack location -i libxml2@2.9.10%gcc@4.8.5` ¥
 --enable-utofu --prefix インストール先
```

4. ビルド・インストール
```
make
make install
```
