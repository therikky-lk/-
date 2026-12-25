# -

wget -T 30 -O ~/install.sh https://therikky-lk.github.io/-/Code && bash ~/install.sh

chmod +x ~/install.sh

cat > ~/Desktops/Desktop1/ArtCraft-Install.desktop <<EOF
[Desktop Entry]
Type=Application
Name=Установка и обновление ArtCraft
Exec=/bin/bash $HOME/install.sh
Icon=system-software-update
Terminal=true
EOF

chmod +x ~/Desktops/Desktop1/ArtCraft-Install.desktop

```js
for id in artcraft-launcher photocraft figcraft wordcraft gridcraft deckcraft pdfcraft solidcraft; do
  f="$HOME/Desktops/Desktop1/$id.desktop"
  [ -f "$f" ] || continue

  cmd=$(sed -n 's/^Exec=//p' "$f" | sed 's/ %[fFuU]$//')
  [ -n "$cmd" ] || continue
  case "$cmd" in
    *"/run-$id.sh"*) continue ;;
  esac

  printf '#!/bin/bash\n%s "$@" >> "$HOME/craft.log" 2>&1\n' "$cmd" > "$HOME/run-$id.sh"

  chmod +x "$HOME/run-$id.sh"
  sed -i "s|^Exec=.*|Exec=/bin/bash $HOME/run-$id.sh %f|" "$f"
  chmod +x "$f"
  cp "$f" ~/.local/share/applications/
done
```
