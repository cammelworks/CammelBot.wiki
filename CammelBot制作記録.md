(2019/8/3)

とりあえず[このページ](https://www.kwbtblog.com/entry/2019/03/21/000000)に従って作業を進める

urlを用意する必要があるっぽい...??

[Pythonでの簡単な導入](https://qiita.com/sukesuke/items/1ac92251def87357fdf6)があったので参考に、以下を実行したら「メェエェ」とレスポンスをくれるbotをワークスペースにインストールした

```bash
$ python3 run.py
```

---

(2020/3/13)

YamakatsuとKugiで共同制作することに

`time` もしくは、 `今何時`で今の時間を通知してくれるようにできた。

次はBotからツイート🐦できるようにしたい。
あとはどこにdeployするかも考えなくては...

[TwitterBotの作り方](https://qiita.com/yuki_bg/items/96a1608aa3f3225386b6)

[TwitterAPIの申請](https://qiita.com/kngsym2018/items/2524d21455aac111cdee)

---

(2020/4/14)

Herokuの無料プランでHerokuサーバーにDeploy完了!!

現在の機能
- `あ` -> `test`
- `time` or `今何時` -> `[Year Date] [Hour]時[Minute]分[Second]秒です`
- その他はオウム返し🦜