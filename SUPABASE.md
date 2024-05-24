
## ローカルのmigrationをリモート環境に反映する方法
- https://zubora-code.net/ja/articles/flutter-supabase-tutorial


```
{projectId}の部分を指定する
# https://supabase.com/dashboard/project/{projectId}

supabase link --project-ref <projectId>

# リモートにpush
supabase db push
```


## リモート環境のDBを削除する方法
- https://knmts.com/as-a-engineer-182/

- 本番のダッシュボードで以下のSQLを実行
````
DROP SCHEMA IF EXISTS public CASCADE;
CREATE SCHEMA public;

GRANT ALL ON SCHEMA public TO postgres;
GRANT ALL ON SCHEMA public TO anon;
GRANT ALL ON SCHEMA public TO authenticated;
GRANT ALL ON SCHEMA public TO service_role;

DROP SCHEMA IF EXISTS supabase_migrations CASCADE;
````

- ローカルとリモートを紐づけて、リモートにpushしたらmigrateが実行される
```
{projectId}の部分を指定する
# https://supabase.com/dashboard/project/{projectId}

supabase link --project-ref <projectId>

# リモートにpush
supabase db push
```


## 本番環境でSNS認証を設定する方法

ここでリダイレクトURLを指定する
- https://supabase.com/dashboard/project/[projectid]/auth/url-configuration

## supabase-js経由でtableを取得する際に、permissionでエラーになる場合

https://zenn.dev/masa5714/articles/e675de708fb381

## supabase authを本番環境で使う場合、必ずredirect urlを追記すること

````
こう書かないと、googleログイン後にhttps://picks-staging.vercel.app/auth/callbackに飛ばない
https://picks-staging.vercel.app/**
````
