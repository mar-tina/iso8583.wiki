Welcome to the iso8583 Golang library wiki!

ISO 8583 is an international standard for financial transaction card originated interchange messaging. It is the [International Organization for Standardization](https://en.wikipedia.org/wiki/International_Organization_for_Standardization) standard for systems that exchange electronic transactions initiated by cardholders using [payment cards](https://en.wikipedia.org/wiki/Payment_card).

To learn more about iso8583 I recommend visiting their [wiki](https://en.wikipedia.org/wiki/ISO_8583)
whereas if you prefer a more concise and shorter guide you can checkout this [link](http://[www.lytsing.org/downloads/iso8583.pdf)


### Library design

Main method for message parsing functionality used is string manipulation. Let's look at the below sample of an isoMessage

```
0800 823A000000000000 04000000000000000 42009061390000109061304200420001
```

Referencing the documentation you would note that this was a network management request given the MTI 0800. 
The order might vary according to your issuer documentation but the second assumption would be that field number 2 823A000000000000 represents the Bitmap etc. With this in mind you could have a string denotation that could be interpreted both ways that is when packing and unpacking the message.

Lets use the below parameters to build the above iso message with our own string


| FieldName   | FieldNum    | Len |
| ----------- | ----------- | --- |
| mti         | 0           |  4  | 
| TxnDateTime | 7           | 10  |
| Stan        | 11          | 19  |
| LocalTransactionTime | 12  | 6   |
| LocalTransactionDate| 13 | 6 | 
| SettlementDate | 15 | 4 |
| NetMgmntInfoCode|  70 | 10 |

```
0:4 7:10 11:19 12:6 13:6 15:4 70:10
```


### Message packing

Things to note before we proceed. The bitmap field has not been defined as it can be interpreted from the available fields
The bitmap field is of length 128 in binary and 16 in hex . Each bit in a bitmap denoted the fields available in an iso Message.
The initial bit indicates whether there is a seconday bitmap field if it's set to 1. 

The bitmap for the above fields would look like this:

```
//primary bitmap
100000100011101::

//seconday bitmap
010000::
```

***in it's entirety length of [primary+secondary] bitmap should be 128 the (::) denotes extra zeros***

Lets begin pack the above message
Some library assumptions:

- The field order in the struct definition is the field order that the messages would be packed in.
- Field and length attributes will always be passed in with the struct definition

The below is what our struct will look like. Json tag is for possibly parsing from an external source 
and is not required.

```go
type NetMgmtREQ struct {
	Mti                  string `field:"0" len:"4" json:"0"`
	TxnDateTime          string `field:"7" len:"10" json:"7"`
	Stan                 string `field:"11" len:"19" json:"11"`
	LocalTransactionTime string `field:"12" len:"6" json:"12"`
	LocalTransactionDate string `field:"13" len:"6" json:"13"`
	SettlementDate       string `field:"15" len:"4" json:"15"`
	NetMgmntInfoCode     string `field:"70" len:"10" json:"70"`
}
```
```go
func Register(definitons ...interface{}) error {
	for i := 0; i < len(definitons); i++ {
		fields := reflect.TypeOf(definitons[i])

		secondaryBitmapFields := []int{} //holds all secondary bitmap field 
		primaryBitmapFields := []int{} //holds all primary bitmap fields [allfields <= 68]
		specstr := "" //holds the bitmap signature

                //STEP 1: loop through all struct fields
                //STEP 2: get all necessary tags [len, field]
                //STEP 3: append fieldNum to relevant arrays i.e sbitmap / pbitmap for later use
                //STEP 4: build signature ie field:len 0:4
		for i := 0; i < fields.NumField(); i++ {
			fieldNum, fieldInfo, err := getFieldInfoFromTag(fields.Field(i))
			if err != nil {
				return err
			}
			if fieldNum > 68 {
				secondaryBitmapFields = append(secondaryBitmapFields, fieldNum)
			} else {
				primaryBitmapFields = append(primaryBitmapFields, fieldNum)
			}

			log.Printf("fi: %s", fieldInfo)
			specstr += " " + fieldInfo
		}

		buildMap := ""
		// build primary bitmap
		if len(secondaryBitmapFields) > 0 {
			p := buildBitMap(primaryBitmapFields, true, true)
			buildMap += p
			s := buildBitMap(secondaryBitmapFields, false, false)
			buildMap += s
		} else {
			p := buildBitMap(primaryBitmapFields, false, true)
			buildMap += p
		}
		store.Put(fields.Name(), specstr, buildMap)
	}

	return nil
}

func buildBitMap(fields []int, isPrimary, initialSetToOne bool) string {
	var bitmap = ""
	sort.Ints(fields)
	zeroed := []byte{'0'}

	if initialSetToOne {
		bitmap += "1"
	}

	for _, field := range fields {
		if !isPrimary {
			field -= 68
		}

		if field > 0 {
                        //STEP 1: getCurrentLength of bitmap
                        //STEP 2: strings.Repeat("0", field) // generate zeroes length of the current field in loop 
                        //STEP 3: append zeroes to current bitmap but skip the len of bitmap + 1 
                        //STEP 4: append "1" to bitmap for the current field
      
			zeroes := bytes.Repeat(zeroed, field) // if field == 7 '0000000'
			currenBitmapLength := len(bitmap) + 1 // len = 2
			bitmap += string(zeroes[currenBitmapLength:]) // ['00[00000]'] reading from index 2 --> taking 5 zeroes
			bitmap += "1" // set the last bit to 1
		}
	}

	if len(bitmap) < 64 {
		zeroes := bytes.Repeat(zeroed, 64)
		bitmap += string(zeroes[len(bitmap):])
	}

	return parseBinToHex(bitmap)
}
```
