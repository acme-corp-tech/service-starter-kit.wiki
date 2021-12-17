
```
find . -name .git -prune -o -type f -not -name run_me.sh -print0 | xargs -0 perl -i -pe "s|acme-corp-tech/service-starter-kit|bool64/brick-starter-kit|g"
find . -name .git -prune -o -type f -not -name run_me.sh -print0 | xargs -0 perl -i -pe "s|service-starter-kit|brick-starter-kit|g"
find . -name .git -prune -o -type f -not -name run_me.sh -print0 | xargs -0 perl -i -pe "s|service_starter_kit|brick_starter_kit|g"
find . -name .git -prune -o -type f -not -name run_me.sh -print0 | xargs -0 perl -i -pe "s|SERVICE_STARTER_KIT|BRICK_STARTER_KIT|g"
find . -name .git -prune -o -type f -not -name run_me.sh -print0 | xargs -0 perl -i -pe "s|Service Starter Kit|Brick Starter Kit|g"
find . -name .git -prune -o -type f -not -name run_me.sh -print0 | xargs -0 perl -i -pe "s|acme-corp-tech/brick|bool64/brick|g"
```