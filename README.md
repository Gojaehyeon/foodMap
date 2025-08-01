# 🍽️ TastyMap

**TastyMap**은 지도 위에 나만의 맛집을 기록할 수 있는 iOS 앱입니다.  
MapKit을 기반으로 현재 위치에서 핀을 추가하고, 별점과 메모, 사진을 저장할 수 있습니다.  
오직 나만의 맛집 지도, 심플한 구조로 간단하게 기록하세요.

---

## ✨ 주요 기능

- 🗺️ MapKit을 활용한 지도 기반 UI
- 📍 핀을 추가하여 맛집 기록
- ⭐ 별점, 📝 메모, 📷 사진 1장 첨부 가능
- ➕ 우측 상단 `+` 버튼으로 맛집 추가 모달 진입
- 💾 SwiftData 기반 로컬 데이터 저장

---

## 🏗️ 기술 스택

| 기능         | 기술                             |
|--------------|----------------------------------|
| 지도         | MapKit, MKAnnotation             |
| 위치         | CoreLocation                     |
| UI           | SwiftUI                          |
| 데이터 저장  | SwiftData (or CoreData)          |
| 이미지 처리  | PHPickerViewController           |

---

## 🧱 데이터 모델 (SwiftData)

```swift
@Model
class Place {
    var id: UUID
    var name: String
    var rating: Int
    var note: String
    var imageData: Data? // 사진 1장
    var latitude: Double
    var longitude: Double
    var createdAt: Date

    init(name: String, rating: Int, note: String, imageData: Data?, coordinate: CLLocationCoordinate2D) {
        self.id = UUID()
        self.name = name
        self.rating = rating
        self.note = note
        self.imageData = imageData
        self.latitude = coordinate.latitude
        self.longitude = coordinate.longitude
        self.createdAt = Date()
    }
}
