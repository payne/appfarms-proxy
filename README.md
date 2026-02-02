sudo cat $(docker inspect oauth2-proxy --format='{{.LogPath}}') | jq -r '.log'

sudo cat $(docker inspect oauth2-proxy --format='{{.LogPath}}') | jq -r '.log' | grep authorized

https://claude.ai/chat/3617cf49-f3da-49ce-b766-d362fc7bf176

