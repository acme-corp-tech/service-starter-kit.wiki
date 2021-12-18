Rename library to upstream name.
```
find . -name .git -prune -o -name .idea -prune -o -type f -print0 | xargs -0 perl -i -pe "s|acme-corp-tech/service-starter-kit|bool64/brick-starter-kit|g"
find . -name .git -prune -o -name .idea -prune -o -type f -print0 | xargs -0 perl -i -pe "s|service-starter-kit|brick-starter-kit|g"
find . -name .git -prune -o -name .idea -prune -o -type f -print0 | xargs -0 perl -i -pe "s|service_starter_kit|brick_starter_kit|g"
find . -name .git -prune -o -name .idea -prune -o -type f -print0 | xargs -0 perl -i -pe "s|SERVICE_STARTER_KIT|BRICK_STARTER_KIT|g"
find . -name .git -prune -o -name .idea -prune -o -type f -print0 | xargs -0 perl -i -pe "s|Service Starter Kit|Brick Starter Kit|g"
find . -name .git -prune -o -name .idea -prune -o -type f -print0 | xargs -0 perl -i -pe "s|acme-corp-tech/brick|bool64/brick|g"

mv ./resources/diagrams/service-starter-kit_components.puml ./resources/diagrams/brick-starter-kit_components.puml
mv ./resources/diagrams/service-starter-kit_relations.puml ./resources/diagrams/brick-starter-kit_relations.puml
mv ./resources/diagrams/service-starter-kit_system.puml ./resources/diagrams/brick-starter-kit_system.puml
git add ./resources/diagrams/brick-starter-kit*

grep -v 'github.com/bool64/brick ' go.mod >go.mod2 && mv go.mod2 go.mod
go mod tidy
make fix-lint
git add .
git commit -m "Rename lib"
```

Merge upstream and resolve conflicts if any.
```
git fetch upstream
git merge upstream/master
```

Rename library back to original name.
```
find . -name .git -prune -o -name .idea -prune -o -type f -print0 | xargs -0 perl -i -pe "s|bool64/brick-starter-kit|acme-corp-tech/service-starter-kit|g"
find . -name .git -prune -o -name .idea -prune -o -type f -print0 | xargs -0 perl -i -pe "s|brick-starter-kit|service-starter-kit|g"
find . -name .git -prune -o -name .idea -prune -o -type f -print0 | xargs -0 perl -i -pe "s|brick_starter_kit|service_starter_kit|g"
find . -name .git -prune -o -name .idea -prune -o -type f -print0 | xargs -0 perl -i -pe "s|BRICK_STARTER_KIT|SERVICE_STARTER_KIT|g"
find . -name .git -prune -o -name .idea -prune -o -type f -print0 | xargs -0 perl -i -pe "s|Brick Starter Kit|Service Starter Kit|g"
find . -name .git -prune -o -name .idea -prune -o -type f -print0 | xargs -0 perl -i -pe "s|bool64/brick|acme-corp-tech/brick|g"

mv ./resources/diagrams/brick-starter-kit_components.puml ./resources/diagrams/service-starter-kit_components.puml
mv ./resources/diagrams/brick-starter-kit_relations.puml ./resources/diagrams/service-starter-kit_relations.puml
mv ./resources/diagrams/brick-starter-kit_system.puml ./resources/diagrams/service-starter-kit_system.puml

grep -v 'github.com/acme-corp-tech/brick ' go.mod >go.mod2 && mv go.mod2 go.mod
go mod tidy
make fix-lint
git add .
git commit -m "Rename lib"
```