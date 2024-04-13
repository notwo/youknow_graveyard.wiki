# 概要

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