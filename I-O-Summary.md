Quick summary of the GPIO:

| I/O Name | Description | Direction | Port Name  | Bit Number  | Notes |
|---|---|---|---|---|--|
| USB Enable | Enables USB pull-ups | Out | Port E  | 0 | Set to 0 to turn pull-ups on.|
| LDO Enable | Enables LDO for peripherals  | Out | Port B  | 3 | Set to 1 to enable LDO. |
| Battery charge enable  | Enables battery charging? | Out | Port B  | 0 | My handwriting was hard to read here; this may be wrong | 
| Power /return | Button | In | Port B  | 1 | 0 = pushed |
| Down | Button | In | Port C  | 5 | 0 = pushed |
| Up | Button | In | Port C  | 4 | 0 = pushed |
| OK | Button | In | Port C  | 3 | 0 = pushed |
| Trigger | Button | In | Port C  | 0 | 0 = pushed |