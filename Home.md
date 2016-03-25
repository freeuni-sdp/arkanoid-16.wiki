#დავალების მიზანი

დავალების მიზანია მოცემული არქიტექტურისა და დიზაინის ფარგლებში კონკრეტული აპლიკაციის რეალიზაცია.

რეალურ კომპანიებში ძალიან ხშირია სიტუაცია როდესაც, დეველოპერები არღვევენ ჩაფიქრებული არქიტექტურისა და დიზაინის ჩარჩოებს, რაც შემდგომ პრობლემებთანაა დაკავშირებული (architectural drift).

###მოცემულია
ეს რეპოზიტორი შეიცავს დასრულებულ თამაშ Arkanoid-ს

###თქვენი ამოცანები
1. გაეცანით და გაიაზრეთ შემოთავაზებული **არქიტექტურა და დიზაინი**
* მოახდინეთ თევენი ნაწილის **რეალიზაცია** - მონიჭებული Issue-ს მიხევით
* გაეცით **წერილობითი პასუხი** Wiki-ში მონიჭებულ Issue-ში დასმულ კითხვებს
* აღწერეთ Wiki ში როგორ განახორციელებდით თქვენს Issue-ს მიხევით მონიჭებულ ამოცანას **საწყისი ვარიანტის**

# თამაში Arkanoid
თამაშის არსი და წესები იხ.-> lmgtfy

**LevelView** ში ხდება Level-ის არჩევა

![LevelView](wiki/LevelView.png)

**SpaceView** თამაში წაგებამდე

![MazeView](wiki/RoomView.png)


---

# ზოგადი არქიტექტურა (Base Architecture)
## (App + Model + UI) აპლიკაციის ზოგადი აგებულება (გამარტივებული)
### ურთიერთქმედება
![Oveview.sequence.uml](wiki/Oveview.sequence.png)
* შექმნის ფაზა App
* თამაშის ციკლი

### შრეები
![Oveview.layers.uml](wiki/Oveview.layers.png)

---

# დეტალური არქიტექტურა და დიზაინი (Detailed Architecture and Design)


## (Model) მოდელის აგებულება
### კლასების ურთიერთდამოკიდებულება
![OverviewModel.class.uml](wiki/OverviewModel.class.png)

### კლასების ურთიერთქმედება
![OverviewModel.sequence.uml](wiki/OverviewModel.sequence.png)

---

## (UI) სამომხმარებლო ინტერფეისის აგებულება
### Model-view-presenter კლასების ურთიერთქმედება
გაეცანით [Model-view-presenter](http://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93presenter)

![ModelViewPresenter.sequence.uml](wiki/ModelViewPresenter.sequence.png)

### View Controller კლასების შექმნა და ორკესტრირება
![OvewrviewUI.sequence.uml](wiki/OvewrviewUI.sequence.png)

---

## თამაშის გაფართოების მექანიზმები
### ახალი ტიპის ობიექტების შემოღება
![Gobj.class.uml](wiki/Gobj.class.png)


შეისწავლეთ ზემოთნაჩვენები კლასები. მოიფიქრეთ როგორ გააფართოვებდით აპლიკაციას შემდეგი ახალი არსებებით:

* ბურთი რომელინ ნელდება
* ნიჩაბი რომელიც ლაზერს ისვრის
* კედელი რომელიც მოძრაობს

---

### UI ტექნოლოგიის ჩანაცვლება Lanterna.Terminal -იდან Swing-ზე
![Views.class.uml](wiki/Views.class.png)

შეისწავლეთ ზემოთნაჩვენები კლასები. მოიფიქრეთ როგორ მოახდენთ ჩანაცვლებას.
