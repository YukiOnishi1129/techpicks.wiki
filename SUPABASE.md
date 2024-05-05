
## ローカルのmigrationをリモート環境に反映する方法
- https://zubora-code.net/ja/articles/flutter-supabase-tutorial


```
{projectId}の部分を指定する
# https://supabase.com/dashboard/project/{projectId}

supabase link --project-ref <projectId>

# リモートにpush
supabase db push
```
