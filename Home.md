#### Natural Scrolling

To enable "Natural Scrolling" you can invert the "Scroll Y Out Scale":

```shell
$ DEV_ID=$(xinput | grep 'Atmel.*Touchpad' | -E 's/.*id=([0-9]+).*/\1/')
$ PROP_ID=$(xinput --list-props 9 | grep 'Scroll Y Out Scale' | sed -E 's/.*\(([0-9]+)\).*/\1/')
$ PROP_VAL=$(xinput --list-props 9 | grep 'Scroll Y Out Scale' | sed -E 's/.*[^.0-9]([.0-9]+)/\1/')
$ xinput --list-props $DEV_ID > backup_touchpad_props.txt
$ xinput --set-float-prop $DEV_ID $PROP_ID -$PROP_VAL
$ xinput --list-props $DEV_ID | grep 'Scroll Y Out Scale'
        Scroll Y Out Scale (414):       -2.500000
```