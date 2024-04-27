# まえがき
* 要件に明記されているケースも必ず試すこと
* 要件を満たしており、クラッシュしないのなら、下記のテストで正しい挙動が確認できなかった場合でもディフェンス次第でOKとすること
* ctrl+v + tabで\tを入力可能、チェックすること
* leaksコマンドを頻繁に打つこと
* グローバル変数がシグナル用に1つしか使用されていないことを以下のコマンドで確認すること
```bash
nm --defined-only minishell | grep -v " T " | grep -v " t "
```
* 以下のコードを適切な位置に追加しfdの閉め忘れをチェックすること
```c
int fd = dup2(1);
printf("%d", fd);
close(fd);
```
# misc
```bash
\
$_
""
" "
```
# echo
```bash
echo - aaa #- aaa
echo -nnnnnn aaa #aaa%
echo -nnnna aaa #-nnnna aaa
echo -n -n -n -n -n aaa #aaa%
```
# exit
```bash
aaa
exit #127でexit
```
```bash
exit a b #numeric argument required, exitする
```
```bash
exit + #numeric argument required
```
```bash
exit - #numeric argument required
```
```bash
exit 1 a #too many arguments, exitしない
```
```bash
exit | exit #exitしない
```
```bash
exit -1 #有効
```
```bash
exit "      42     " #42でexit
```
```bash
exit <LONG_MAX + 1> #numeric argument required
```
# Return value of a process
```bash
aaa
ls | echo $? #0
```
# Signals
```bash
#ctrl+c
echo $? #1
```
```bash
./minishell
./minishell
#ctrl+c連打
```
```bash
top
#ctrl+\
```
# Double/Single Quotes
```bash
l"s" #有効
"l"s #有効
```
# env
```bash
export aaa
env #aaaは出力されない
```
# export
```bash
export #ascii順で、declare -x key="value"もしくはdeclare -x keyの羅列が出力される
```
```bash
export $aaa $bbb $ccc
#declareが出力される
```
```bash
export a=" touch a b c d e "
$a
```
```bash
export a=" export b=c d=e" f=g
$a
```
```bash
export 1 #not a valid identifier
```
# unset
```bash
unset PATH
env
```
```bash
unset PAT
env
```
```bash
unset PATH
ls #No such file or directory
```
```bash
unset TERM
clear #TERM environment variable not set
```
# cd
```bash
#zsh/bash
mkdir dne
cd dne
rm -rf ../dne
#minishell起動
cd . #error retrieving current directory
cd .. #有効
```
```bash
#zsh/bash
mkdir noperm
chmod -x ../noperm
#minishell起動
cd . #error retrieving current directory
cd .. #有効
```
# pwd
```bash
mkdir dne
cd dne
rm -rf ../dne
pwd #有効
```
```bash
mkdir dne
cd dne
chmod -x ../dne
pwd #有効
```
```bash
#cdの2ケースと同じ条件を作る
pwd #error retrieving current directory
```
# Relative path
```bash
mkdir dir
./dir #is a directory
```
# Environment path
```bash
#コマンドど同名の実行ファイルをカレントディレクトリに作成(lsなど)
export PATH=$PWD:$PATH
ls #作成した方のlsが実行される
```
# Redirection
```bash
> a #aが作成される
```
```bash
echo > outfile aaa
cat outfile #aaa
```
```bash
echo aaa > outfile1 > outfile2 > outfile3
cat outfile1 #有効
cat outfile2 #有効
cat outfile3 #aaa
```
```bash
cat << "
cat << EOF" #シングルクオーテーションでも同様のチェック
```
```bash
cat <<
#ctrl+c
```
# Pipes
```bash
echo aaa > outfile | cat -e #出力なし
cat outfile #aaa
```
```bash
ls | ls | aaa
echo $? #127
aaa | ls | ls
echo $? #0
```
# Environment variables
```bash
export PS1="minishell$ "
bash #プロンプトが書き換わっている
```

# あとがき
```bash
while [ 1 ]
do
kill -s SIGINT <pid>
done
```