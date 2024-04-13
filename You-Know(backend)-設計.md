# 設計

## システム構成
TBD

## API Doc
* [仕様書ダウンロード](https://you-know-j3fh.onrender.com/api/schema)
* [仕様書](https://you-know-j3fh.onrender.com/api/docs/)
* [Redoc](https://you-know-j3fh.onrender.com/api/redoc/)

※後でURL変更予定

## E-R図
<details>
<summary>ここをクリック</summary>

<img src="https://github.com/notwo/youknow/assets/2118233/552a1962-bfac-42b9-9a47-578347ed510f" width="1200"> 
</details>

## データ例

<details>
<summary>ここをクリック</summary>

|項目名|データ|
|----|----
|ライブラリ名|遊戯王|
|ライブラリ説明|遊戯王OCGで自分が持っているカード|
|カテゴリ名|-|
|カテゴリ説明|-|
|キーワード|ブルーアイズホワイトドラゴン|
|キーワード説明|バニラ最強、今ではサポート多数のため実用性はあり|
|タグ|モンスター、UR、上級|

|項目名|データ|
|----|----
|ライブラリ名|外食記録|
|ライブラリ説明|これまでに行った飲食店の食レポまとめ|
|カテゴリ名|家系ラーメン|
|カテゴリ説明|-|
|キーワード|武術家|
|キーワード説明|駅チカ、うまい、コスパ良し。実は朝からやってる|
|タグ|大井町駅周辺、ご飯無料、コスパ良し|

|項目名|データ|
|----|----
|ライブラリ名|経歴|
|ライブラリ説明|自分の職務や学歴などの経歴をまとめたもの|
|カテゴリ名|学歴|
|カテゴリ説明|2011卒|
|キーワード|法政大学|
|キーワード説明|小金井キャンパスには情報科学部と工学部しかないよ|
|タグ|理系、小金井市|

</details>

## ルーティング
<details>
<summary>ここをクリック</summary>

<pre>
$ python manage.py show_urls
/       you_know.views.index.IndexView  you_know:index
/api/   rest_framework.routers.APIRootView      api-root
/api/\.<format>/        rest_framework.routers.APIRootView      api-root
/api/docs/      drf_spectacular.views.SpectacularSwaggerView    swagger-ui
/api/redoc/     drf_spectacular.views.SpectacularRedocView      redoc
/api/schema/    drf_spectacular.views.SpectacularAPIView        schema
/api/users/     you_know.views.custom_user.CustomUserAjaxViewSet        customuser-list
/api/users/     you_know.views.custom_user.CustomUserAjaxViewSet        customuser-list
/api/users/<pk>/        you_know.views.custom_user.CustomUserAjaxViewSet        customuser-detail
/api/users/<pk>/        you_know.views.custom_user.CustomUserAjaxViewSet        customuser-detail
/api/users/<pk>\.<format>/      you_know.views.custom_user.CustomUserAjaxViewSet        customuser-detail
/api/users/<you_know_customuser_pk>/libraries/  you_know.views.library.LibraryAjaxViewSet       library-list
/api/users/<you_know_customuser_pk>/libraries/<library_pk>/categories/  you_know.views.category.CategoryAjaxViewSet category-list
/api/users/<you_know_customuser_pk>/libraries/<library_pk>/categories/<category_pk>/keywords/   you_know.views.keyword.KeywordAjaxViewSet   keyword-list
/api/users/<you_know_customuser_pk>/libraries/<library_pk>/categories/<category_pk>/keywords/<pk>/ you_know.views.keyword.KeywordAjaxViewSet        keyword-detail
/api/users/<you_know_customuser_pk>/libraries/<library_pk>/categories/<category_pk>/keywords/<pk>/move/     you_know.views.keyword.KeywordAjaxViewSet       keyword-move
/api/users/<you_know_customuser_pk>/libraries/<library_pk>/categories/<category_pk>/keywords/multi_delete/  you_know.views.keyword.KeywordAjaxViewSet       keyword-multi-delete
/api/users/<you_know_customuser_pk>/libraries/<library_pk>/categories/<category_pk>/keywords/search_by_content/     you_know.views.keyword.KeywordAjaxViewSet       keyword-search-by-content
/api/users/<you_know_customuser_pk>/libraries/<library_pk>/categories/<category_pk>/keywords/search_by_tag/ you_know.views.keyword.KeywordAjaxViewSet       keyword-search-by-tag
/api/users/<you_know_customuser_pk>/libraries/<library_pk>/categories/<pk>/     you_know.views.category.CategoryAjaxViewSet category-detail
/api/users/<you_know_customuser_pk>/libraries/<library_pk>/categories/multi_delete/     you_know.views.category.CategoryAjaxViewSet category-multi-delete
/api/users/<you_know_customuser_pk>/libraries/<library_pk>/categories/search_by_content/        you_know.views.category.CategoryAjaxViewSet category-search-by-content
/api/users/<you_know_customuser_pk>/libraries/<library_pk>/categories/search_by_tag/    you_know.views.category.CategoryAjaxViewSet category-search-by-tag
/api/users/<you_know_customuser_pk>/libraries/<pk>/     you_know.views.library.LibraryAjaxViewSet  library-detail
/api/users/<you_know_customuser_pk>/libraries/multi_delete/     you_know.views.library.LibraryAjaxViewSet   library-multi-delete
/api/users/<you_know_customuser_pk>/libraries/search_by_content/        you_know.views.library.LibraryAjaxViewSet   library-search-by-content
/api/users/<you_know_customuser_pk>/libraries/search_by_tag/    you_know.views.library.LibraryAjaxViewSet   library-search-by-tag
/api/users/<you_know_customuser_pk>/tags/       you_know.views.tag.TagAjaxViewSet       tag-list
/api/users/<you_know_customuser_pk>/tags/<pk>/  you_know.views.tag.TagAjaxViewSet       tag-detail
/api/users/email_duplicated/    you_know.views.custom_user.CustomUserAjaxViewSet        customuser-email-duplicated
/api/users/email_duplicated/    you_know.views.custom_user.CustomUserAjaxViewSet        customuser-email-duplicated
/api/users/email_duplicated\.<format>/  you_know.views.custom_user.CustomUserAjaxViewSet        customuser-email-duplicated
/api/users/username_duplicated/ you_know.views.custom_user.CustomUserAjaxViewSet        customuser-username-duplicated
/api/users/username_duplicated/ you_know.views.custom_user.CustomUserAjaxViewSet        customuser-username-duplicated
/api/users/username_duplicated\.<format>/       you_know.views.custom_user.CustomUserAjaxViewSet   customuser-username-duplicated
/api/users\.<format>/   you_know.views.custom_user.CustomUserAjaxViewSet        customuser-list
/user_setting/user/delete_account_reason/<token>        you_know.views.user_setting.UserDeleteAccountReasonView     you_know:delete_account_reason
/user_setting/user/delete_account_reason_done/  you_know.views.user_setting.UserDeleteAccountReasonDoneView you_know:delete_account_reason_done
(env1)

</pre>
</details>