# Giáo Trình Tự Học React Native Thực Chiến (Lộ Trình 14 Ngày)

> [!TIP]
> **Thiết kế cá nhân hóa dành riêng cho bạn**
> - **Xuất phát điểm:** Đã nắm JavaScript & React cơ bản → Giáo trình bỏ qua phần nhập môn JS/JSX cơ bản, thay vào đó **đối chiếu trực tiếp React Web → React Native** để bạn chuyển đổi tư duy nhanh nhất.
> - **Mục tiêu:** Hiểu sâu bản chất kiến trúc, hiệu năng, bảo mật và quy trình chuẩn để tự xây dựng app di động thực tế / đi làm.
> - **Phương pháp học:** **Bản chất trước → Code mẫu chạy được giải thích từng dòng → Bẫy thực tế khi đi làm (Production Pitfalls) → Bài tập tự tay làm trên Expo Snack / Expo Go.**
> - **Nguồn biên soạn:** Phủ trọn **100% nội dung 45 tài liệu môn học** (32 bộ Slide + 4 CheatSheet + 9 tài liệu/lab tham khảo).

---

## Chiến Lược Học 14 Ngày (2 Tuần)

```mermaid
flowchart TD
    W1["TUẦN 1: Nền tảng, UI, Navigation & State (Ngày 1–7)"]
    W2["TUẦN 2: Input, Lists, Debug, DB, Notifications & Build (Ngày 8–14)"]
    W1 --> D1["Ngày 1–2: Kiến trúc 4 luồng, Expo Snack & Cấu trúc dự án"]
    D1 --> D3["Ngày 3–4: Core Components, StyleSheet, Flexbox & Styled-Components"]
    D3 --> D5["Ngày 5: React Navigation (Stack, Drawer, Tabs)"]
    D5 --> D6["Ngày 6–7: State Management (useState, useReducer, Context, Redux Toolkit)"]
    D6 --> W2
    W2 --> D8["Ngày 8–9: Touch/Form (Formik+Yup), FlatList/SectionList & AsyncStorage"]
    D8 --> D10["Ngày 10: Debugging, React DevTools Profiler & Error Handling"]
    D10 --> D11["Ngày 11–12: SQLite Offline-first, Remote DB (REST/GraphQL/WS) & Firebase"]
    D11 --> D13["Ngày 13: Local & Push Notifications (Expo + Firebase FCM)"]
    D13 --> D14["Ngày 14: EAS Build APK, Publish & Tích hợp Gemini AI / Maps / Camera"]
```

> [!IMPORTANT]
> **Quy tắc chọn môi trường thực hành:**
> - **Ngày 1 → Ngày 10 & SQLite / Local Notification:** Chạy trực tiếp trên trình duyệt tại `https://snack.expo.dev` và quét mã QR bằng ứng dụng **Expo Go** trên điện thoại thật (không cần cài Android Studio).
> - **Ngày 12–14 (Firebase Native FCM, Google Maps, Build APK):** Cần chuyển sang **EAS Build** (`eas-cli`) hoặc **Development Build** (`expo-dev-client` + `npx expo prebuild`) vì dùng mã native vượt ngoài giới hạn của Expo Go.

---

# TUẦN 1: NỀN TẢNG, GIAO DIỆN, ĐIỀU HƯỚNG & QUẢN LÝ STATE

---

## Ngày 1–2: Hiểu Sâu Bản Chất React Native & Thiết Lập Expo
*(Nguồn: Slides 1–6, OR 1, React Native Comparison PDF, Lab Expo Snack)*

### 1. Bản chất: React Native khác React Web ở đâu?
Khi bạn code React Web, JSX biên dịch thành thẻ HTML trên **DOM của trình duyệt**. Khi bạn code React Native, JSX **không dùng trình duyệt hay WebView** — nó ánh xạ trực tiếp sang **Native UI Components thật của hệ điều hành**:

| Khía cạnh | React (Web) | React Native (Mobile) |
|---|---|---|
| Khối chứa | `<div>` | `<View>` → `UIView` (iOS) / `android.view.View` (Android) |
| Văn bản | `<p>`, `<span>`, `<h1>` | `<Text>` *(bắt buộc mọi chữ phải nằm trong `<Text>`)* |
| Styling | File CSS / SCSS | JavaScript Object (`StyleSheet.create`), camelCase |
| Layout mặc định | Block / Flex `row` | Mọi `<View>` mặc định là Flexbox hướng **`column`** |
| Tương tác | `onClick` | `onPress` (trên `Button`, `TouchableOpacity`, `Pressable`) |

### 2. So sánh nhanh với các Framework di động khác (để biết khi nào chọn RN khi đi làm)
- **React Native vs Flutter:** RN dùng JS/React (tận dụng đội ngũ web) và render native component thật; Flutter dùng Dart, biên dịch thẳng ra mã máy ARM và tự vẽ UI bằng engine riêng → Flutter mạnh hơn ở animation cực nặng/UI tùy biến cao, RN mạnh ở tốc độ tiếp cận, hệ sinh thái JS và cảm giác native tự nhiên.
- **React Native vs Ionic:** Ionic chạy HTML/CSS/JS trong **WebView** (cần Capacitor/Cordova gọi phần cứng) → hiệu năng và cảm giác kém native hơn RN.
- **React Native vs Xamarin:** Xamarin dùng C#/.NET (phù hợp hệ sinh thái Microsoft/Visual Studio), cộng đồng nhỏ hơn RN.
- **React Native vs Swift/Kotlin (Native thuần):** Native thuần cho hiệu năng đỉnh cao nhất nhưng phải nuôi **2 codebase và 2 đội ngũ riêng**. RN là điểm cân bằng tối ưu nhất cho phần lớn ứng dụng doanh nghiệp.

### 3. Kiến trúc dưới nắp capo (4 luồng & Bridge vs New Architecture)
Để viết app mượt **60 FPS** (mỗi khung hình chỉ có **16.6ms** để render), bạn bắt buộc phải hiểu 4 luồng (threads) của React Native:

```mermaid
flowchart LR
    JS["1. JavaScript Thread\n(Hermes/JSC: chạy logic, state, React reconciliation)"]
    BR["JS Bridge (JSON bất đồng bộ)\n/ New Architecture (JSI, Fabric, Turbo Modules)"]
    SH["2. Shadow Thread\n(Yoga Layout Engine: tính toán Flexbox -> tọa độ x,y,w,h)"]
    UI["3. Main / UI Thread\n(Vẽ native UI, nhận touch, chạy animation - KHÔNG block >16ms)"]
    NM["4. Native Module Threads\n(Tác vụ nặng: Camera, GPS, xử lý ảnh, SDK native)"]

    JS <--> BR
    BR <--> SH
    SH --> UI
    BR <--> NM
```

- **Virtual DOM & Diffing:** Khi state thay đổi, React tạo cây Virtual DOM mới trong bộ nhớ JS, so sánh (diff) với cây cũ và chỉ gửi phần chênh lệch qua Bridge/JSI xuống Shadow Tree → Main Thread cập nhật đúng view thay đổi.
- **Điểm nghẽn kinh điển:** Ở kiến trúc cũ, mọi dữ liệu qua **JS Bridge** đều phải tuần tự hóa thành JSON theo lô bất đồng bộ (serialization overhead). Nếu bạn truyền ảnh lớn hoặc tính toán nặng trên JS Thread, khung hình sẽ rớt FPS. **New Architecture** (từ 2021–nay) thay thế bằng **Fabric** (renderer mới) và **Turbo Modules** (gọi native đồng bộ trực tiếp không qua JSON Bridge).

### 4. Cấu trúc dự án Expo & Thực hành đầu tiên trên Expo Snack
- Khởi tạo cục bộ: `npx create-expo-app@latest` (Full template có thư mục `app/`, `components/`, `constants/`, `hooks/`, `assets/`, `scripts/`, `app.json`, `babel.config.js`) hoặc thêm `--template blank` (chỉ còn `App.js` tối giản).
- **Thực hành ngay trên Expo Snack (`https://snack.expo.dev`):** Mở trình duyệt → Create a Snack → Dán code dưới đây → Chuyển sang tab **My Device** và quét QR bằng app **Expo Go** trên điện thoại:

```jsx
import React, { useState } from 'react';
import { View, Text, Button, StyleSheet } from 'react-native';

export default function App() {
  // State lưu số lần bấm — khi setCount chạy, Virtual DOM diff và chỉ cập nhật đúng thẻ <Text>
  const [count, setCount] = useState(0);

  return (
    // View tương đương <div>, flex: 1 để chiếm toàn bộ màn hình
    <View style={styles.container}>
      <Text style={styles.title}>Xin chào React Native!</Text>
      <Text style={styles.counter}>Bạn đã bấm: {count} lần</Text>
      {/* Button dùng prop title và onPress (không phải onClick) */}
      <Button title="Tăng +1" onPress={() => setCount(prev => prev + 1)} />
    </View>
  );
}

// StyleSheet.create đăng ký style bằng ID tĩnh giúp tối ưu hiệu năng truyền sang native
const styles = StyleSheet.create({
  container: { flex: 1, justifyContent: 'center', alignItems: 'center', gap: 12 },
  title: { fontSize: 22, fontWeight: 'bold' },
  counter: { fontSize: 18, color: '#2563eb' },
});
```

> [!WARNING]
> **Bẫy thực tế:** Nếu bạn gõ chuỗi trực tiếp trong `<View>Hello</View>` mà không bọc trong `<Text>`, app sẽ **crash ngay lập tức** (khác hoàn toàn với `<div>Hello</div>` trên web).

---

## Ngày 3–4: 7 Core Components, Styling, Flexbox & Styled-Components
*(Nguồn: Slides 7, 9, 10, 11 + CheatSheet 1 & 2)*

### 1. 7 Core Components bắt buộc thuộc lòng
1. `View`: Khối chứa layout, hỗ trợ Flexbox, chạm và accessibility.
2. `Text`: Hiển thị chữ (hỗ trợ lồng `<Text>` bên trong `<Text>` để đổi màu/đậm một đoạn).
3. `Image`: Ảnh cục bộ `source={require('./assets/logo.png')}` hoặc ảnh mạng `source={{ uri: 'https://...' }}` *(ảnh mạng bắt buộc phải khai báo `width` và `height` nếu không sẽ không hiện!)*.
4. `Button`: Nút đơn giản (`title`, `onPress`), khó tùy biến giao diện → đi làm thường dùng `TouchableOpacity` hoặc `Pressable`.
5. `TextInput`: Ô nhập liệu controlled (`value`, `onChangeText`, `placeholder`).
6. `ScrollView`: Cuộn nội dung cố định/ít phần tử (render **tất cả** con cùng lúc).
7. `FlatList`: Danh sách dữ liệu dài (chỉ render những item đang nhìn thấy trên màn hình).

### 2. Bản chất Styling & Flexbox trong React Native
- **Luôn dùng `StyleSheet.create()` ngoài hàm render:** Tách biệt logic, kiểm tra lỗi thuộc tính tĩnh và tránh tạo object mới mỗi lần re-render.
- **Gộp style theo thứ tự ưu tiên:** `style={[styles.base, isActive && styles.active]}` — phần tử đứng **bên phải ghi đè bên trái**.
- **Style theo hệ điều hành & Dark Mode:** Dùng `Platform.select({ ios: ..., android: ... })`, tách file `Button.ios.js` / `Button.android.js`, và hook `useColorScheme()` (`'light'` | `'dark'`).
- **Flexbox — Điểm khác biệt lớn nhất với CSS Web:**
  - `flexDirection` mặc định là **`'column'`** (trục chính dọc, trục phụ ngang).
  - Vì trục chính là dọc nên `justifyContent` căn theo **chiều dọc**, còn `alignItems` căn theo **chiều ngang** (ngược lại với web khi chưa đổi `flexDirection: 'row'`).
  - Quên `flex: 1` ở container gốc là nguyên nhân số 1 khiến layout bị co rúm hoặc `FlatList` không cuộn được.

### 3. Code mẫu thực chiến: Card hồ sơ có Dark Mode + `Platform.select` + Flexbox
```jsx
import React from 'react';
import { View, Text, Image, StyleSheet, Platform, useColorScheme } from 'react-native';

export default function ProfileCard() {
  // Tự động đọc chế độ Sáng/Tối từ hệ điều hành điện thoại
  const colorScheme = useColorScheme();
  const isDark = colorScheme === 'dark';

  return (
    // Gộp mảng style: nếu isDark === true thì styles.darkCard ghi đè backgroundColor
    <View style={[styles.screen, isDark && styles.darkScreen]}>
      <View style={[styles.card, isDark && styles.darkCard]}>
        {/* flexDirection: 'row' đổi trục chính sang NGANG */}
        <View style={styles.headerRow}>
          <Image
            source={{ uri: 'https://i.pravatar.cc/150?img=12' }}
            style={styles.avatar} // Ảnh URI bắt buộc có width & height
          />
          {/* flex: 1 giúp khối chữ chiếm hết phần chiều ngang còn lại, không bị tràn */}
          <View style={styles.infoCol}>
            <Text style={[styles.name, isDark && styles.darkText]}>Nguyễn Minh Anh</Text>
            <Text style={styles.role}>React Native Developer</Text>
          </View>
        </View>

        {/* 3 cột chia đều không gian bằng flex: 1 */}
        <View style={styles.statsRow}>
          <View style={styles.statBox}><Text style={styles.statNum}>12</Text><Text>Apps</Text></View>
          <View style={styles.statBox}><Text style={styles.statNum}>4.9★</Text><Text>Rating</Text></View>
          <View style={styles.statBox}><Text style={styles.statNum}>2 năm</Text><Text>Kinh nghiệm</Text></View>
        </View>
      </View>
    </View>
  );
}

const styles = StyleSheet.create({
  screen: { flex: 1, justifyContent: 'center', padding: 16, backgroundColor: '#f1f5f9' },
  darkScreen: { backgroundColor: '#0f172a' },
  card: {
    backgroundColor: '#ffffff',
    borderRadius: 16,
    padding: 16,
    // Đổ bóng khác nhau giữa iOS (shadow*) và Android (elevation)
    ...Platform.select({
      ios: { shadowColor: '#000', shadowOpacity: 0.12, shadowRadius: 8, shadowOffset: { width: 0, height: 4 } },
      android: { elevation: 5 },
    }),
  },
  darkCard: { backgroundColor: '#1e293b' },
  headerRow: { flexDirection: 'row', alignItems: 'center', marginBottom: 16 },
  avatar: { width: 64, height: 64, borderRadius: 32, marginRight: 12 },
  infoCol: { flex: 1 },
  name: { fontSize: 18, fontWeight: '700', color: '#0f172a' },
  darkText: { color: '#f8fafc' },
  role: { fontSize: 14, color: '#64748b', marginTop: 2 },
  statsRow: { flexDirection: 'row', borderTopWidth: 1, borderColor: '#e2e8f0', paddingTop: 12 },
  statBox: { flex: 1, alignItems: 'center' },
  statNum: { fontSize: 16, fontWeight: '700', color: '#2563eb' },
});
```

### 4. Styled-Components (CSS-in-JS cho dự án có Design System)
Cài đặt `npm i styled-components`, import từ `'styled-components/native'`:
```jsx
import styled, { ThemeProvider } from 'styled-components/native';

// ĐỊNH NGHĨA BÊN NGOÀI component để tránh tạo lại class mỗi lần render!
const ActionButton = styled.TouchableOpacity`
  background-color: ${props => (props.primary ? props.theme.primary : '#e2e8f0')};
  padding: 12px 20px;
  border-radius: 10px;
`;
```

---

## Ngày 5: Điều Hướng Đa Màn Hình Với React Navigation
*(Nguồn: Slide 8 + CheatSheet 1)*

### 1. Bản chất & 3 loại Navigator chuẩn
Trên web bạn đổi URL bằng React Router; trên mobile bạn quản lý **ngăn xếp màn hình (screen stack)** và cử chỉ vuốt quay lại (swipe-back) bằng **React Navigation**.
- Cài đặt chuẩn với Expo:
  ```bash
  npx expo install @react-navigation/native react-native-screens react-native-safe-area-context
  npx expo install @react-navigation/native-stack @react-navigation/bottom-tabs @react-navigation/drawer react-native-gesture-handler
  ```
- **Chọn đúng loại Navigator:**
  - **Stack (`createNativeStackNavigator`):** Luồng tuần tự (Danh sách → Chi tiết → Thanh toán).
  - **Bottom Tabs (`createBottomTabNavigator`):** 3–5 mục chính ngang hàng ở đáy màn hình (Home, Search, Profile).
  - **Drawer (`createDrawerNavigator`):** Menu trượt từ cạnh trái cho nhiều mục phụ (Settings, Help, Logout).

### 2. Code mẫu thực chiến: Nested Navigator (Stack lồng trong Bottom Tabs) + Truyền `params`
```jsx
import React from 'react';
import { View, Text, Button } from 'react-native';
import { NavigationContainer } from '@react-navigation/native';
import { createNativeStackNavigator } from '@react-navigation/native-stack';
import { createBottomTabNavigator } from '@react-navigation/bottom-tabs';

const Stack = createNativeStackNavigator();
const Tab = createBottomTabNavigator();

// Màn hình danh sách trong Stack
function HomeScreen({ navigation }) {
  return (
    <View style={{ flex: 1, justifyContent: 'center', alignItems: 'center' }}>
      <Text>Màn hình chính</Text>
      {/* Truyền dữ liệu qua tham số thứ 2 của navigation.navigate */}
      <Button
        title="Xem chi tiết sản phẩm #42"
        onPress={() => navigation.navigate('Detail', { itemId: 42, title: 'Tai nghe Bluetooth' })}
      />
    </View>
  );
}

// Màn hình chi tiết đọc dữ liệu từ route.params
function DetailScreen({ route, navigation }) {
  const { itemId, title } = route.params; // Destructure an toàn các params đã truyền
  return (
    <View style={{ flex: 1, justifyContent: 'center', alignItems: 'center', gap: 10 }}>
      <Text>Mã SP: {itemId} — {title}</Text>
      <Button title="Quay lại" onPress={() => navigation.goBack()} />
    </View>
  );
}

// Gom Home + Detail thành 1 Stack để đặt vào Tab đầu tiên
function HomeStack() {
  return (
    <Stack.Navigator>
      <Stack.Screen name="HomeMain" component={HomeScreen} options={{ title: 'Trang chủ' }} />
      <Stack.Screen name="Detail" component={DetailScreen} options={{ title: 'Chi tiết' }} />
    </Stack.Navigator>
  );
}

function ProfileScreen() {
  return <View style={{ flex: 1, justifyContent: 'center', alignItems: 'center' }}><Text>Hồ sơ cá nhân</Text></View>;
}

export default function App() {
  return (
    // NavigationContainer bắt buộc bọc ngoài cùng 1 lần duy nhất
    <NavigationContainer>
      <Tab.Navigator screenOptions={{ headerShown: false }}>
        <Tab.Screen name="HomeTab" component={HomeStack} options={{ title: 'Khám phá' }} />
        <Tab.Screen name="ProfileTab" component={ProfileScreen} options={{ title: 'Tài khoản' }} />
      </Tab.Navigator>
    </NavigationContainer>
  );
}
```

> [!TIP]
> **Nguyên tắc kiến trúc đi làm:** Không lồng quá **3 cấp Navigator** (tránh xung đột cử chỉ vuốt và tốn bộ nhớ). Bật `lazy: true` cho Tab để màn hình chỉ mount khi người dùng thực sự bấm vào tab đó.

---

## Ngày 6–7: Quản Lý State Từ Cục Bộ Đến Toàn Cục
*(Nguồn: Slides 12–14 + CheatSheet 2)*

### 1. Ma trận quyết định: Khi nào dùng `useState`, `useReducer`, `Context API`, hay `Redux Toolkit`?

| Công cụ | Dùng khi nào? | Tránh dùng khi nào? |
|---|---|---|
| **`useState`** | UI state đơn giản, độc lập (`isOpen`, `searchText`, `count`) | Nhiều trường phụ thuộc nhau, logic chuyển trạng thái phức tạp |
| **`useReducer`** | Form nhiều trường, giỏ hàng, state máy trạng thái `(state, action) => newState` | State quá đơn giản (chỉ 1 boolean) gây rườm rà |
| **`Context API`** | Chia sẻ dữ liệu **ít thay đổi** xuyên nhiều cấp (Theme, Ngôn ngữ, User Auth) để tránh prop drilling | Dữ liệu cập nhật liên tục (gõ phím, vị trí GPS, scroll) vì **mọi consumer đều re-render** khi value đổi |
| **`Redux Toolkit (RTK)`** | App trung bình–lớn, nhiều màn hình dùng chung state phức tạp, cần Time-Travel Debugging & chuẩn hóa team | App 1–2 màn hình đơn giản hoặc MVP cần ra mắt gấp |

### 2. Code mẫu 1: `useReducer` cho Form nhiều trường (thay vì 5 cái `useState`)
```jsx
import React, { useReducer } from 'react';
import { View, TextInput, Button, Text } from 'react-native';

const initialState = { name: '', email: '' };

// Hàm thuần khiết (pure function): không sửa trực tiếp state cũ, luôn trả về object mới
function formReducer(state, action) {
  switch (action.type) {
    case 'SET_FIELD':
      return { ...state, [action.field]: action.value };
    case 'RESET':
      return initialState;
    default:
      return state;
  }
}

export default function UserForm() {
  const [state, dispatch] = useReducer(formReducer, initialState);

  return (
    <View style={{ padding: 20, gap: 10 }}>
      <TextInput
        placeholder="Họ tên"
        value={state.name}
        onChangeText={val => dispatch({ type: 'SET_FIELD', field: 'name', value: val })}
        style={{ borderWidth: 1, padding: 8 }}
      />
      <TextInput
        placeholder="Email"
        value={state.email}
        onChangeText={val => dispatch({ type: 'SET_FIELD', field: 'email', value: val })}
        style={{ borderWidth: 1, padding: 8 }}
      />
      <Text>Đang nhập: {state.name} ({state.email})</Text>
      <Button title="Xóa trắng" onPress={() => dispatch({ type: 'RESET' })} />
    </View>
  );
}
```

### 3. Code mẫu 2: Redux Toolkit chuẩn hiện đại (`createSlice` + `configureStore` + `Provider`)
```jsx
// 1. counterSlice.js — createSlice tự sinh action creators và xử lý immutability (nhờ Immer)
import { createSlice, configureStore } from '@reduxjs/toolkit';
import { Provider, useSelector, useDispatch } from 'react-redux';
import { View, Text, Button } from 'react-native';

const counterSlice = createSlice({
  name: 'counter',
  initialState: { value: 0 },
  reducers: {
    increment: state => { state.value += 1; }, // Trông như mutate nhưng RTK tự tạo bản sao bất biến
    decrement: state => { state.value -= 1; },
  },
});

const { increment, decrement } = counterSlice.actions;

// 2. store.js — Single Source of Truth duy nhất của toàn ứng dụng
const store = configureStore({
  reducer: { counter: counterSlice.reducer },
});

// 3. Component đọc state bằng useSelector và gửi action bằng useDispatch
function CounterScreen() {
  const value = useSelector(state => state.counter.value);
  const dispatch = useDispatch();

  return (
    <View style={{ flex: 1, justifyContent: 'center', alignItems: 'center', gap: 10 }}>
      <Text style={{ fontSize: 28 }}>{value}</Text>
      <Button title="Cộng" onPress={() => dispatch(increment())} />
      <Button title="Trừ" onPress={() => dispatch(decrement())} />
    </View>
  );
}

// 4. App.js — Bọc Provider ở gốc
export default function App() {
  return (
    <Provider store={store}>
      <CounterScreen />
    </Provider>
  );
}
```

> [!IMPORTANT]
> **Best practice với Context API:** Nếu dùng Context, luôn tách nhỏ theo miền nghiệp vụ (`AuthContext`, `ThemeContext`, `CartContext`) thay vì nhét tất cả vào một `AppContext` khổng lồ — tránh hiện tượng đổi 1 biến nhỏ làm re-render cả ứng dụng.

---

# TUẦN 2: INPUT, LISTS, DEBUG, DATABASE, NOTIFICATIONS & BUILD

---

## Ngày 8–9: User Input, Formik + Yup, FlatList/SectionList & AsyncStorage
*(Nguồn: Slides 15–17 + CheatSheet 3)*

### 1. UX Form chuẩn di động & Validation với Formik + Yup
Trên di động, bàn phím ảo sẽ che mất ô nhập nếu không xử lý đúng. **Công thức UX chuẩn** khi làm form:
1. Bọc `KeyboardAvoidingView` (`behavior={Platform.OS === 'ios' ? 'padding' : 'height'}`).
2. Bọc `TouchableWithoutFeedback` với `onPress={Keyboard.dismiss}` để chạm ra ngoài là ẩn bàn phím.
3. Dùng **Formik** quản lý giá trị/chạm (`touched`) + **Yup** định nghĩa luật kiểm tra dữ liệu, chỉ hiển thị lỗi khi `touched.email && errors.email`.
4. Luôn đặt `keyboardType` (`email-address`, `phone-pad`, `numeric`) và `secureTextEntry` cho mật khẩu.

```jsx
import React from 'react';
import { KeyboardAvoidingView, TouchableWithoutFeedback, Keyboard, View, Text, TextInput, TouchableOpacity, Platform, StyleSheet } from 'react-native';
import { Formik } from 'formik';
import * as Yup from 'yup';

// Định nghĩa schema validation bằng Yup tách biệt khỏi UI
const LoginSchema = Yup.object().shape({
  email: Yup.string().email('Email không hợp lệ').required('Bắt buộc nhập email'),
  password: Yup.string().min(6, 'Mật khẩu tối thiểu 6 ký tự').required('Bắt buộc nhập mật khẩu'),
});

export default function LoginForm() {
  return (
    <KeyboardAvoidingView style={{ flex: 1 }} behavior={Platform.OS === 'ios' ? 'padding' : 'height'}>
      <TouchableWithoutFeedback onPress={Keyboard.dismiss}>
        <View style={styles.container}>
          <Formik
            initialValues={{ email: '', password: '' }}
            validationSchema={LoginSchema}
            onSubmit={values => alert(`Đăng nhập: ${values.email}`)}
          >
            {({ handleChange, handleBlur, handleSubmit, values, errors, touched }) => (
              <View style={{ gap: 10 }}>
                <TextInput
                  style={styles.input}
                  placeholder="Email"
                  keyboardType="email-address"
                  autoCapitalize="none"
                  onChangeText={handleChange('email')}
                  onBlur={handleBlur('email')}
                  value={values.email}
                />
                {touched.email && errors.email && <Text style={styles.err}>{errors.email}</Text>}

                <TextInput
                  style={styles.input}
                  placeholder="Mật khẩu"
                  secureTextEntry
                  onChangeText={handleChange('password')}
                  onBlur={handleBlur('password')}
                  value={values.password}
                />
                {touched.password && errors.password && <Text style={styles.err}>{errors.password}</Text>}

                <TouchableOpacity style={styles.btn} onPress={handleSubmit} activeOpacity={0.7}>
                  <Text style={styles.btnText}>Đăng nhập</Text>
                </TouchableOpacity>
              </View>
            )}
          </Formik>
        </View>
      </TouchableWithoutFeedback>
    </KeyboardAvoidingView>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1, justifyContent: 'center', padding: 20 },
  input: { borderWidth: 1, borderColor: '#cbd5e1', borderRadius: 8, padding: 12 },
  err: { color: '#dc2626', fontSize: 13 },
  btn: { backgroundColor: '#2563eb', padding: 14, borderRadius: 8, alignItems: 'center', minHeight: 44 },
  btnText: { color: '#fff', fontWeight: '600' },
});
```

### 2. Danh sách hiệu năng cao (`FlatList` & `SectionList`)
- **Bản chất Virtualization:** `FlatList` chỉ mount các mục trong vùng nhìn thấy (`windowSize`) + số mục ban đầu (`initialNumToRender={8}`), giải phóng bộ nhớ các mục cuộn xa.
- **Tối ưu thực chiến:**
  - `keyExtractor` phải trả về chuỗi ID duy nhất, ổn định (không dùng index nếu danh sách có thêm/xóa).
  - Bọc item component bằng `React.memo` (giảm 40–60% thời gian render).
  - **Pull-to-Refresh:** `refreshing={isRefreshing}` + `onRefresh={handleRefresh}`.
  - **Infinite Scroll chống gọi trùng API (race condition):**
    ```jsx
    const loadMore = async () => {
      if (loading || !hasMore) return; // Chặn gọi đúp khi đang tải hoặc đã hết dữ liệu
      setLoading(true);
      // fetch(page + 1) ...
    };
    ```
    Gắn `onEndReached={loadMore}`, `onEndReachedThreshold={0.4}` và `ListFooterComponent={loading ? <ActivityIndicator /> : null}`.
  - Dùng **`SectionList`** khi dữ liệu phân theo nhóm có tiêu đề dính (`sections={[{ title: 'Hôm nay', data: [...] }]}`, `renderSectionHeader`, `stickySectionHeadersEnabled`).

### 3. Lưu trữ cục bộ `AsyncStorage` (và giới hạn bảo mật!)
- Cài đặt: `npm install @react-native-async-storage/async-storage`.
- **Bản chất:** Key-Value cục bộ, bất đồng bộ, **chỉ lưu chuỗi** (cần `JSON.stringify` / `JSON.parse`), giới hạn ~6MB, và **KHÔNG MÃ HÓA**.
- **Quy tắc bảo mật đi làm:**
  - `AsyncStorage`: lưu cài đặt theme, ngôn ngữ, cache danh sách, trạng thái đã xem onboarding.
  - `expo-secure-store`: **bắt buộc dùng cho JWT token, mật khẩu, API key** (có mã hóa phần cứng Keychain/Keystore, giới hạn ~2KB/value).
- **Mẹo hiệu năng:** Dùng `multiSet` / `multiGet` / `multiRemove` nhanh hơn ~40% so với gọi `setItem` trong vòng lặp; luôn đặt tiền tố namespace cho key (vd: `'@myapp:settings:theme'`) và bọc trong `try/catch`.

---

## Ngày 10: Debugging, Đo Hiệu Năng & Xử Lý Lỗi Thực Chiến
*(Nguồn: Slides 18–19 + CheatSheet 4 + 2 PDF Debugging & React DevTools)*

### 1. Bộ công cụ gỡ lỗi bắt buộc biết
1. **Developer Menu:** Lắc điện thoại thật (`Shake`), `Ctrl + M` (Android Emulator Windows), `Cmd + Ctrl + Z` (iOS Simulator).
   - **Element Inspector:** Chạm trực tiếp vào bất kỳ nút/chữ nào trên màn hình để soi `margin`, `padding`, `fontSize`, cây component.
   - **Performance Monitor:** Theo dõi trực tiếp 4 chỉ số sống còn:
     - **RAM Usage** & **JS Heap (JSC):** Tăng mãi không giảm → dấu hiệu rò rỉ bộ nhớ (*memory leak*, thường do quên cleanup listener trong `useEffect`).
     - **Number of Views:** Số view quá lớn → cần chuyển sang `FlatList` hoặc làm phẳng cây component.
     - **UI FPS & JS FPS:** Nếu **JS FPS tụt** → code JS đang chạy nặng hoặc re-render quá mức; nếu **UI FPS tụt** → layout/animation quá nặng.
2. **React DevTools & Profiler:**
   - Soi Component Tree, **sửa trực tiếp `props`/`state`/`hooks`/`Context` real-time** để test edge case (`null`, chuỗi rỗng) mà không cần reload app.
   - **Profiler Tab (Flame Chart & Ranked Chart):** Tìm chính xác component nào render chậm nhất và lý do nó re-render → xử lý bằng bộ ba tối ưu:
     - `React.memo(Component)`: Ngăn re-render khi props không đổi.
     - `useMemo(() => compute(), [deps])`: Cache kết quả tính toán nặng.
     - `useCallback(() => fn(), [deps])`: Giữ nguyên tham chiếu hàm truyền xuống component con.

### 2. 5 nhóm lỗi phổ biến & Mẫu xử lý lỗi API chuẩn (`try-catch-finally`)
5 nhóm lỗi: **Syntax** (lỗi JSX, thiếu module) · **Runtime** (`TypeError` truy cập thuộc tính của `undefined`) · **Style/Layout** (vỡ UI không báo crash) · **Dependency/Native** (lệch phiên bản/linking) · **Network** (timeout, mất mạng).

```jsx
const fetchProducts = async () => {
  setLoading(true);
  setError(null);
  try {
    const response = await fetch('https://api.example.com/products');
    // fetch KHÔNG tự ném lỗi với HTTP 404/500 — phải tự kiểm tra response.ok!
    if (!response.ok) throw new Error(`Lỗi máy chủ: HTTP ${response.status}`);
    const data = await response.json();
    setProducts(data);
  } catch (err) {
    // Graceful Degradation: hiển thị thông báo thân thiện thay vì crash app
    setError(err.message || 'Không thể kết nối mạng');
  } finally {
    // Luôn tắt spinner dù thành công hay thất bại
    setLoading(false);
  }
};
```
*(Khi đi làm kết hợp thêm `@react-native-community/netinfo` để kiểm tra trạng thái mạng và chiến lược **retry có exponential backoff**).*

---

## Ngày 11–12: Cơ Sở Dữ Liệu Di Động (SQLite Offline-First, Remote DB & Firebase)
*(Nguồn: Slides 26–30 + Labs SQLite & Firebase + PDF React Native with Firebase)*

### 1. Kiến trúc dữ liệu: Embedded (Offline) vs Remote (Cloud)
- **Embedded Database (chạy trực tiếp trên máy người dùng, không cần mạng):**
  - **SQLite:** Chuẩn SQL, **ACID**, gọn nhẹ trong 1 file duy nhất — lựa chọn phổ biến nhất (React Native dùng `expo-sqlite` hoặc `react-native-sqlite-storage`).
  - **Realm:** Hướng đối tượng, đa luồng nhanh, hỗ trợ offline-first + sync.
  - **Couchbase Lite:** NoSQL JSON + Full-Text Search + đồng bộ server.
  - *Tối ưu SQLite:* Đánh **index** cho cột hay lọc `WHERE`, gom nhiều lệnh ghi vào **transaction**, tránh `SELECT *`.
- **Remote Database (trên Cloud, đa người dùng, đồng bộ real-time):**
  - **Firebase Firestore** (Document/Collection — chat, mạng xã hội), **Firebase Realtime DB** (1 cây JSON cực nhanh), **Supabase** (PostgreSQL mã nguồn mở + real-time), **MongoDB Atlas**, **DynamoDB**, **Azure Cosmos DB**.
- **Giao thức kết nối từ App lên Backend:**
  - **RESTful API:** Đơn giản, phổ biến (`GET/POST/PUT/DELETE`), dễ gặp over-fetching.
  - **GraphQL:** Client yêu cầu đúng trường cần thiết → tiết kiệm băng thông di động.
  - **WebSockets:** Kết nối hai chiều liên tục → chat, tỉ số trực tiếp.
  - **Chuẩn vận hành Production:** Luôn dùng **HTTPS (SSL/TLS)**, xác thực **JWT / OAuth 2.0**, phân trang (pagination), HTTP caching (`ETag`/`TTL`), mục tiêu SLA: Uptime **99.9%**, phản hồi **<500ms**, lỗi **<1%**.

### 2. Code mẫu thực chiến: App Ghi Chú với SQLite (`expo-sqlite` chạy được trên Expo Snack Android)
*(Dựa theo Lab `Enahnce SQLite Database in a React Native App.pdf`, đã sửa lỗi vòng lặp `useEffect` vô hạn để chạy chuẩn production!)*

```jsx
import React, { useState, useEffect } from 'react';
import { View, Text, TextInput, Pressable, FlatList, Alert, StyleSheet } from 'react-native';
import * as SQLite from 'expo-sqlite';

export default function NotesApp() {
  const [db, setDb] = useState(null);
  const [note, setNote] = useState('');
  const [notes, setNotes] = useState([]);

  // 1. Mở DB và tạo bảng 1 LẦN DUY NHẤT khi app khởi chạy (dependency array rỗng [])
  useEffect(() => {
    (async () => {
      const database = await SQLite.openDatabaseAsync('notes.db');
      await database.execAsync(
        'CREATE TABLE IF NOT EXISTS Notes (id INTEGER PRIMARY KEY AUTOINCREMENT, content TEXT NOT NULL);'
      );
      setDb(database);
      const rows = await database.getAllAsync('SELECT * FROM Notes ORDER BY id DESC');
      setNotes(rows);
    })();
  }, []);

  // Hàm đọc lại danh sách từ SQLite
  const refreshNotes = async (database = db) => {
    if (!database) return;
    const rows = await database.getAllAsync('SELECT * FROM Notes ORDER BY id DESC');
    setNotes(rows);
  };

  // 2. CREATE — Luôn dùng dấu ? (parameterized query) để chống SQL Injection
  const addNote = async () => {
    if (!note.trim() || !db) return Alert.alert('Thông báo', 'Vui lòng nhập nội dung ghi chú');
    await db.runAsync('INSERT INTO Notes (content) VALUES (?);', [note.trim()]);
    setNote('');
    await refreshNotes();
  };

  // 3. DELETE — Xóa theo id
  const deleteNote = async (id) => {
    if (!db) return;
    await db.runAsync('DELETE FROM Notes WHERE id = ?;', [id]);
    await refreshNotes();
  };

  return (
    <View style={styles.container}>
      <Text style={styles.title}>Ghi Chú Offline (SQLite)</Text>
      <TextInput style={styles.input} placeholder="Nhập ghi chú..." value={note} onChangeText={setNote} />
      <Pressable style={styles.addBtn} onPress={addNote}>
        <Text style={styles.btnText}>+ Thêm ghi chú</Text>
      </Pressable>

      <FlatList
        data={notes}
        keyExtractor={item => item.id.toString()}
        renderItem={({ item }) => (
          <View style={styles.row}>
            <Text style={styles.noteText}>{item.content}</Text>
            <Pressable style={styles.delBtn} onPress={() => deleteNote(item.id)}>
              <Text style={styles.btnText}>Xóa</Text>
            </Pressable>
          </View>
        )}
      />
    </View>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1, padding: 20, paddingTop: 50, backgroundColor: '#fff' },
  title: { fontSize: 22, fontWeight: '700', marginBottom: 16, textAlign: 'center' },
  input: { borderWidth: 1, borderColor: '#cbd5e1', borderRadius: 8, padding: 12, marginBottom: 10 },
  addBtn: { backgroundColor: '#4f46e5', padding: 14, borderRadius: 8, alignItems: 'center', marginBottom: 16 },
  row: { flexDirection: 'row', justifyContent: 'space-between', alignItems: 'center', padding: 12, backgroundColor: '#f8fafc', borderRadius: 8, marginBottom: 8 },
  noteText: { flex: 1, fontSize: 16 },
  delBtn: { backgroundColor: '#ef4444', paddingHorizontal: 12, paddingVertical: 8, borderRadius: 6 },
  btnText: { color: '#fff', fontWeight: '600' },
});
```

### 3. Hệ sinh thái Firebase (BaaS) — 3 thao tác cốt lõi
Tải tệp cấu hình `google-services.json` (Android) / `GoogleService-Info.plist` (iOS) từ Firebase Console, sau đó dùng:
- **Authentication:** `await auth().createUserWithEmailAndPassword(email, password)`
- **Firestore (NoSQL real-time):**
  ```js
  await firestore().collection('Users').add({ name: 'An', age: 22 });
  const snapshot = await firestore().collection('Users').get();
  ```
- **Cloud Storage:** `await storage().ref('images/avatar.jpg').putFile(localFilePath)`

---

## Ngày 13: Hệ Thống Thông Báo (Local, In-App & Push Notifications với FCM)
*(Nguồn: Slides 22–25, 31 + Lab Creating Notifications with Firebase)*

### 1. Phân biệt rõ 3 loại thông báo
- **In-App Notifications** (chỉ hiện khi đang mở app, không cần xin quyền): **Toast** (nhẹ, tự tắt), **Modal** (bắt buộc xác nhận), **Banner**, **Tooltip**, **Badge**.
- **Local Notifications** (app tự lên lịch trên máy, không cần internet): nhắc uống thuốc, báo thức, deadline.
- **Push Notifications** (gửi từ Server qua **FCM** trên Android và **APNs** trên iOS, nhận kể cả khi đóng app): tin nhắn mới, trạng thái đơn hàng, flash sale.

### 2. Code mẫu thực chiến: Local Notification + Lắng nghe sự kiện & Dọn dẹp (`expo-notifications`)
*(Chạy trực tiếp trên **điện thoại thật** qua Expo Snack + Expo Go)*:

```jsx
import React, { useEffect, useState } from 'react';
import { View, Text, Pressable, Alert, Platform } from 'react-native';
import * as Notifications from 'expo-notifications';

// 1. Bắt buộc cấu hình handler để thông báo vẫn hiển thị khi app ĐANG MỞ (foreground)
Notifications.setNotificationHandler({
  handleNotification: async () => ({
    shouldShowAlert: true,
    shouldPlaySound: true,
    shouldSetBadge: false,
  }),
});

export default function NotificationDemo() {
  const [granted, setGranted] = useState(false);

  useEffect(() => {
    (async () => {
      // Android 8+ bắt buộc tạo Notification Channel để thông báo có âm thanh/rung
      if (Platform.OS === 'android') {
        await Notifications.setNotificationChannelAsync('default', {
          name: 'Thông báo chung',
          importance: Notifications.AndroidImportance.MAX,
        });
      }
      // Xin quyền hiển thị thông báo (iOS 10+ và Android 13+ POST_NOTIFICATIONS)
      const { status: existing } = await Notifications.getPermissionsAsync();
      let finalStatus = existing;
      if (existing !== 'granted') {
        const { status } = await Notifications.requestPermissionsAsync();
        finalStatus = status;
      }
      setGranted(finalStatus === 'granted');
    })();

    // Lắng nghe khi người dùng BẤM vào thông báo (dùng để deep-link tới màn hình đích)
    const responseSub = Notifications.addNotificationResponseReceivedListener(response => {
      const targetScreen = response.notification.request.content.data?.screen;
      Alert.alert('Bạn vừa mở thông báo', `Điều hướng tới màn hình: ${targetScreen}`);
    });

    // BẮT BUỘC dọn dẹp listener khi unmount để tránh memory leak!
    return () => responseSub.remove();
  }, []);

  const triggerLocalNotification = async () => {
    if (!granted) return Alert.alert('Thiếu quyền', 'Hãy cấp quyền thông báo trong Cài đặt.');
    await Notifications.scheduleNotificationAsync({
      content: {
        title: 'Nhắc nhở học React Native 📬',
        body: 'Bạn đã hoàn thành 90% lộ trình 14 ngày!',
        data: { screen: 'Lesson13' }, // Payload phục vụ deep-linking
        sound: true,
      },
      trigger: { seconds: 2 }, // Hiện sau 2 giây
    });
  };

  return (
    <View style={{ flex: 1, justifyContent: 'center', alignItems: 'center' }}>
      <Pressable onPress={triggerLocalNotification} style={{ backgroundColor: '#7c3aed', padding: 16, borderRadius: 10 }}>
        <Text style={{ color: '#fff', fontWeight: '600' }}>Gửi thông báo sau 2 giây</Text>
      </Pressable>
    </View>
  );
}
```

### 3. Kiến trúc Push Notification với Firebase (FCM) khi đi làm
1. Đăng ký app Android trên Firebase Console với đúng `package` trong `app.json` (vd: `com.yourname.myapp`), tải `google-services.json` đặt vào `android/app/` (sau khi chạy `npx expo prebuild --platform android`).
2. Lấy Push Token trên thiết bị thật: `await Notifications.getExpoPushTokenAsync({ projectId })` và gửi lưu vào Database của backend gắn với `userId`.
3. Backend gửi thông báo bằng **Firebase Admin SDK** hoặc **FCM HTTP v1 API** — **tuyệt đối không để Server Key trong mã nguồn app**.
4. **4 lỗi FCM hay gặp nhất thực tế:** Chứng chỉ iOS (40%), không cập nhật khi token refresh (35%), sai định dạng payload (27%), không hiện khi app ở chế độ background/closed (22%).

---

## Ngày 14: Build APK, Phát Hành App & Tích Hợp Tính Năng Nâng Cao
*(Nguồn: Slides 20–21, 32 + CheatSheet 4)*

### 1. Quy trình 4 bước tạo file Android APK bằng EAS Build (không cần Android Studio)
```bash
npm install -g eas-cli                 # Bước 1: Cài EAS CLI toàn cục
eas login                              # Bước 2: Đăng nhập tài khoản Expo
eas build:configure                    # Bước 3: Tự tạo tệp eas.json
eas build -p android --profile preview # Bước 4: Build file .apk trên cloud → nhận QR/link tải
```

### 2. Quản lý phiên bản & Cập nhật App
- **`versionCode` (số nguyên: `1`, `2`, `3`...):** Bắt buộc tăng sau mỗi lần phát hành — Android dựa vào số này để cho phép cài đè bản mới.
- **`versionName` (chuỗi SemVer: `"1.2.0"`):** Hiển thị cho người dùng.
- Cài đè giữ nguyên dữ liệu cũ qua ADB: `adb install -r path/to/app.apk` (yêu cầu cùng package name và cùng chữ ký developer keystore).
- **Kênh phát hành:** Google Play Store ($25 một lần, chia 30%, tiếp cận lớn nhất), **GitHub Releases** (miễn phí 0%, cực tiện gửi file APK beta cho tester), GetJar, Aptoide.

### 3. Nâng cấp lên Development Build & 3 tính năng nâng cao khi đi làm
Khi tích hợp thư viện chứa mã native (không có sẵn trong Expo Go), chạy:
```bash
npx expo install expo-dev-client
npx expo prebuild
npx expo run:android   # hoặc npx expo run:ios
```
3 tích hợp trọng tâm trong giáo trình:
1. **Gemini AI (`@google/generative-ai`):** Tách logic vào `geminiService.js` để chat văn bản và phân tích ảnh (encode base64 từ ImagePicker). **Lưu ý bảo mật production:** Dùng biến môi trường `.env` lúc dev, nhưng khi release bắt buộc gọi qua **backend proxy server** để không lộ API key trong bundle app.
2. **Google Maps (`react-native-maps` + `expo-location`):** Bật Maps SDK trên Google Cloud, khai báo API key trong `app.json` → `npx expo prebuild --clean` → dùng `<MapView provider={PROVIDER_GOOGLE} showsUserLocation />` (container phải có `flex: 1` hoặc kích thước cố định).
3. **Image Picker & Media (`expo-image-picker`, `expo-image-manipulator`):** Xin quyền `requestMediaLibraryPermissionsAsync()` → chọn/chụp ảnh → **luôn nén/resize ảnh** trước khi upload lên server/Firebase Storage để tiết kiệm băng thông và tránh crash bộ nhớ.

---

## Dự Án Tốt Nghiệp Mini (Đề Xuất Tự Làm Trong Ngày 13–14)
Để kiểm chứng bạn đã thực sự làm chủ toàn bộ 45 tài liệu môn học, hãy tự ghép các khối đã học thành **1 ứng dụng "Smart Travel Notes"**:
1. **Navigation:** Bottom Tabs (`Ghi chú` + `Hồ sơ`) với Stack lồng bên trong (`Danh sách` → `Chi tiết`).
2. **Form & Validation:** Tạo ghi chú mới bằng **Formik + Yup** + chọn ảnh đính kèm bằng `expo-image-picker`.
3. **Storage:** Lưu danh sách ghi chú offline bằng **`expo-sqlite`** (`FlatList` + Pull-to-Refresh), lưu cài đặt Dark Mode bằng **`AsyncStorage`**.
4. **Notification:** Nút đặt lịch nhắc xem lại ghi chú bằng **`expo-notifications`**.
5. **Đóng gói:** Build ra file `.apk` cài thật trên điện thoại bằng **`eas build -p android --profile preview`**.
