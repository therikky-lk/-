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

```
G=~/glibc/lib/x86_64-linux-gnu
W=~/craft/wordcraft-0.22.0-linux-x86_64/bin/wordcraft

"$G/ld-linux-x86-64.so.2" --library-path "$G:/lib/x86_64-linux-gnu:/usr/lib/x86_64-linux-gnu" --argv0 "$W" "$W"
```

```
W=~/craft/wordcraft-0.22.0-linux-x86_64/bin/wordcraft
G=~/glibc/lib/x86_64-linux-gnu

cp "$W" "$W.test"

patchelf --set-interpreter "$G/ld-linux-x86-64.so.2" --set-rpath "$G" "$W.test"

"$W.test"
```

```
P=$(find ~/Загрузки -type f -name patchelf | head -1)
chmod +x "$P"
"$P" --version
```

```
W=~/craft/wordcraft-0.22.0-linux-x86_64/bin/wordcraft
G=~/glibc/lib/x86_64-linux-gnu

cp "$W" "$W.test"

"$P" --set-interpreter "$G/ld-linux-x86-64.so.2" --add-rpath "$G" "$W.test"

"$W.test"
```
```
G=~/glibc/lib/x86_64-linux-gnu
W=~/craft/wordcraft-0.22.0-linux-x86_64/bin/wordcraft

LD_LIBRARY_PATH="$G" "$W.test"
```

```
cat ~/Desktops/Desktop1/wordcraft.desktop
cat ~/run-wordcraft.sh
cat ~/craft-run.sh
```
```
cp ~/craft-run.sh ~/craft-run.sh.bak

cat > ~/craft-run.sh <<'EOF'
#!/bin/bash

G="$HOME/glibc/lib/x86_64-linux-gnu"
APP="$1"
shift

cd "$HOME" || exit 1

export LD_LIBRARY_PATH="$G"

exec "$APP" "$@" >> "$HOME/craft.log" 2>&1
EOF

chmod +x ~/craft-run.sh
```

```
cat > ~/craft-run.sh <<'EOF'
#!/bin/bash

G="$HOME/glibc/lib/x86_64-linux-gnu"

if [ $# -eq 0 ]; then
    echo "ERROR: no application argument" >> "$HOME/craft.log"
    exit 1
fi

export LD_LIBRARY_PATH="$G"

cd "$HOME" || exit 1

exec "$@" >> "$HOME/craft.log" 2>&1
EOF

chmod +x ~/craft-run.sh
```

```
F="$HOME/Desktops/Desktop1/wordcraft.desktop"
W="$HOME/craft/wordcraft-0.22.0-linux-x86_64/bin/wordcraft.test"

sed -i "s|^Exec=.*|Exec=/bin/bash $HOME/craft-run.sh $W %f|" "$F"

chmod +x "$F"
cp "$F" ~/.local/share/applications/
```

```
cat > ~/run-wordcraft.sh <<'EOF'
#!/bin/bash
export LD_LIBRARY_PATH="$HOME/glibc/lib/x86_64-linux-gnu"
exec "$HOME/craft/wordcraft-0.22.0-linux-x86_64/bin/wordcraft.test" "$@"
EOF

chmod +x ~/run-wordcraft.sh

sed -i "s|^Exec=.*|Exec=/bin/bash $HOME/run-wordcraft.sh %f|" ~/Desktops/Desktop1/wordcraft.desktop

cp ~/Desktops/Desktop1/wordcraft.desktop ~/.local/share/applications/
```

```
F=~/Desktops/Desktop1/wordcraft.desktop

sed -i "s|^Exec=.*|Exec=$HOME/run-wordcraft.sh %f|" "$F"

chmod +x ~/run-wordcraft.sh "$F"

cp "$F" ~/.local/share/applications/

gio set "$F" metadata::trusted true
```

```
cat > ~/Desktops/Desktop1/WordCraft-new.desktop <<EOF
[Desktop Entry]
Type=Application
Name=WordCraft NEW
Exec=$HOME/run-wordcraft.sh
Terminal=false
Path=$HOME
Icon=accessories-text-editor
EOF

chmod +x ~/Desktops/Desktop1/WordCraft-new.desktop
```

```
F=~/Desktops/Desktop1/wordcraft.desktop

cp "$F" ~/wordcraft.desktop.bak

sed -i "s|^Exec=.*|Exec=$HOME/run-wordcraft.sh|" "$F"

chmod +x "$F"
cp "$F" ~/.local/share/applications/

rm -f ~/Desktops/Desktop1/WordCraft-new.desktop
```
