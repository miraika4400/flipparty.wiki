### テクスチャ/モデルの読み込みについて

1. テクスチャ/モデルをプロジェクト内のファイルに入れる
1. resource_texture.h/resource_model.hの列挙に入れたモデルの識別コードを追加する
    >resource_texture.h
    >>![2d6c7edda59924a129f1f3eb92654761](https://user-images.githubusercontent.com/72964973/120949892-82417000-c780-11eb-9aca-b9f9bd63cbcf.png)
1. resource_texture.cpp/resource_model.cppにパスを書き込む
    >resource_texture.cpp
    >>![ec702fc6be052d51f6d92cd08dfacda6](https://user-images.githubusercontent.com/72964973/120949972-bc127680-c780-11eb-830e-fde098a6e256.png)
1. `CResourceTexture::GetTexture(CResourceTexture::識別コード)`のような形で呼び出す*includeを忘れないように
    >title.cpp
    >>![af74f22b0d008e83203cd64f0c582563](https://user-images.githubusercontent.com/72964973/120950337-8752ef00-c781-11eb-9b57-140671e48c38.png)


識別コードとパスの順番は連動してるので注意 **とくに競合時など**


