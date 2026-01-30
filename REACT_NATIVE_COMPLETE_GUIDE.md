# 📚 TÀI LIỆU HOÀN CHỈNH REACT NATIVE

> **Tài liệu học tập đầy đủ** - Soạn theo slide môn học React Native

---

# 📖 MỤC LỤC

1. [PHẦN 1: CORE COMPONENTS FOR MOBILE DEVELOPMENT](#phần-1-core-components-for-mobile-development)
2. [PHẦN 2: STYLES AND LAYOUT](#phần-2-styles-and-layout)
3. [PHẦN 3: PLATFORM API](#phần-3-platform-api)
4. [PHẦN 4: NATIVE MODULES](#phần-4-native-modules)
5. [PHẦN 5: STORING DATA & NAVIGATOR](#phần-5-storing-data--navigator)

---

# PHẦN 1: CORE COMPONENTS FOR MOBILE DEVELOPMENT

## 📌 Session 09–14

### 1. Mục tiêu học tập

Sau khi hoàn thành phần này, bạn sẽ:

- ✅ Hiểu và sử dụng thành thạo các **Core Components** trong React Native
- ✅ Sử dụng **List Views** (FlatList, SectionList) để hiển thị dữ liệu hiệu quả
- ✅ Sử dụng **Navigator** để điều hướng giữa các màn hình
- ✅ Làm việc với các **Android APIs** và **iOS APIs** riêng biệt
- ✅ Hiểu sự khác biệt giữa React Native và React Web

---

## 2. BASIC COMPONENTS

### 2.1 View Component

#### 📖 Khái niệm

`View` là thành phần **cơ bản nhất** trong React Native, đóng vai trò như một container để chứa các component khác.

#### 🔄 So sánh với Native

| Platform | Tương đương |
|----------|-------------|
| iOS | `UIView` |
| Android | `android.view.View` |
| Web | `<div>` (không hỗ trợ scroll) |

#### 💡 Công dụng chính

- **Layout**: Sắp xếp các component con
- **Styling**: Áp dụng style (màu nền, border, padding, margin...)
- **Container**: Nhóm các component lại với nhau
- **Touch handling**: Xử lý sự kiện chạm (kết hợp với Touchable)

#### 📝 Cú pháp cơ bản

```jsx
import { View, StyleSheet } from 'react-native';

const MyComponent = () => {
  return (
    <View style={styles.container}>
      {/* Các component con */}
    </View>
  );
};

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#fff',
    padding: 16,
  },
});
```

#### 🎯 Props quan trọng

| Prop | Kiểu | Mô tả |
|------|------|-------|
| `style` | ViewStyle | Style cho View |
| `onLayout` | function | Callback khi layout thay đổi |
| `pointerEvents` | string | Kiểm soát touch events |
| `accessible` | boolean | Hỗ trợ accessibility |
| `accessibilityLabel` | string | Label cho screen reader |

#### ⚠️ Lưu ý quan trọng

```jsx
// ❌ SAI - View không tự scroll
<View style={{ height: 100 }}>
  {/* Nội dung dài hơn 100px sẽ bị cắt */}
</View>

// ✅ ĐÚNG - Dùng ScrollView nếu cần scroll
<ScrollView style={{ height: 100 }}>
  {/* Nội dung có thể scroll */}
</ScrollView>
```

---

### 2.2 Text Component

#### 📖 Khái niệm

`Text` là component duy nhất để hiển thị văn bản trong React Native.

#### 🔄 So sánh với Native

| Platform | Tương đương |
|----------|-------------|
| iOS | `UITextView` |
| Android | `TextView` |
| Web | `<p>`, `<span>` |

#### ⚠️ Quy tắc bắt buộc

```jsx
// ❌ SAI - Text KHÔNG được nằm trực tiếp trong View
<View>
  Hello World  {/* Lỗi! */}
</View>

// ✅ ĐÚNG - Text phải nằm trong component Text
<View>
  <Text>Hello World</Text>
</View>
```

#### 📝 Cú pháp và ví dụ

```jsx
import { Text, StyleSheet } from 'react-native';

const TextExample = () => {
  return (
    <View>
      {/* Text cơ bản */}
      <Text>Hello World</Text>
      
      {/* Text với style */}
      <Text style={styles.title}>Tiêu đề</Text>
      
      {/* Text lồng nhau (nested) */}
      <Text style={styles.paragraph}>
        Đây là văn bản thường và{' '}
        <Text style={styles.bold}>đây là chữ đậm</Text>
        {' '}và <Text style={styles.italic}>đây là chữ nghiêng</Text>
      </Text>
      
      {/* Text với số dòng giới hạn */}
      <Text numberOfLines={2} ellipsizeMode="tail">
        Văn bản rất dài sẽ bị cắt sau 2 dòng...
      </Text>
      
      {/* Text có thể nhấn */}
      <Text 
        onPress={() => console.log('Pressed!')}
        style={styles.link}
      >
        Nhấn vào đây
      </Text>
    </View>
  );
};

const styles = StyleSheet.create({
  title: {
    fontSize: 24,
    fontWeight: 'bold',
    color: '#333',
  },
  paragraph: {
    fontSize: 16,
    lineHeight: 24,
  },
  bold: {
    fontWeight: 'bold',
  },
  italic: {
    fontStyle: 'italic',
  },
  link: {
    color: 'blue',
    textDecorationLine: 'underline',
  },
});
```

#### 🎯 Props quan trọng

| Prop | Kiểu | Mô tả |
|------|------|-------|
| `style` | TextStyle | Style cho Text |
| `numberOfLines` | number | Giới hạn số dòng |
| `ellipsizeMode` | 'head' \| 'middle' \| 'tail' \| 'clip' | Cách cắt text |
| `onPress` | function | Callback khi nhấn |
| `onLongPress` | function | Callback khi nhấn giữ |
| `selectable` | boolean | Cho phép chọn/copy text |
| `adjustsFontSizeToFit` | boolean | Tự điều chỉnh font size |

#### 🎨 Text Style Properties

```jsx
const textStyles = {
  // Font
  fontSize: 16,
  fontWeight: 'bold', // 'normal', 'bold', '100'-'900'
  fontStyle: 'italic', // 'normal', 'italic'
  fontFamily: 'Arial',
  
  // Color
  color: '#333',
  
  // Alignment
  textAlign: 'center', // 'left', 'right', 'center', 'justify'
  textAlignVertical: 'center', // Android only
  
  // Decoration
  textDecorationLine: 'underline', // 'none', 'underline', 'line-through'
  textDecorationColor: 'red',
  textDecorationStyle: 'solid', // 'solid', 'double', 'dotted', 'dashed'
  
  // Spacing
  letterSpacing: 2,
  lineHeight: 24,
  
  // Transform
  textTransform: 'uppercase', // 'none', 'uppercase', 'lowercase', 'capitalize'
  
  // Shadow
  textShadowColor: 'rgba(0,0,0,0.3)',
  textShadowOffset: { width: 1, height: 1 },
  textShadowRadius: 2,
};
```

---

### 2.3 Image Component

#### 📖 Khái niệm

`Image` dùng để hiển thị hình ảnh từ nhiều nguồn khác nhau.

#### 🔄 So sánh với Native

| Platform | Tương đương |
|----------|-------------|
| iOS | `UIImageView` |
| Android | `ImageView` |
| Web | `<img>` |

#### 📁 Các nguồn ảnh

##### 1. Static Image (Local)

```jsx
// Ảnh trong project
<Image source={require('./assets/logo.png')} />

// Hoặc với biến
const logo = require('./assets/logo.png');
<Image source={logo} />
```

##### 2. Network Image (URL)

```jsx
// ⚠️ BẮT BUỘC phải có width và height
<Image 
  source={{ uri: 'https://example.com/image.png' }}
  style={{ width: 200, height: 200 }}
/>

// Với headers (nếu cần authentication)
<Image 
  source={{
    uri: 'https://example.com/image.png',
    headers: {
      Authorization: 'Bearer token123',
    },
  }}
  style={{ width: 200, height: 200 }}
/>
```

##### 3. Base64 Image

```jsx
<Image 
  source={{ uri: 'data:image/png;base64,iVBORw0KGgo...' }}
  style={{ width: 100, height: 100 }}
/>
```

##### 4. Camera/Gallery Image

```jsx
// Sau khi chọn ảnh từ picker
<Image 
  source={{ uri: selectedImage.uri }}
  style={{ width: 200, height: 200 }}
/>
```

#### 📝 Ví dụ đầy đủ

```jsx
import { Image, StyleSheet, View } from 'react-native';

const ImageExample = () => {
  return (
    <View style={styles.container}>
      {/* Local image */}
      <Image 
        source={require('./assets/logo.png')}
        style={styles.logo}
      />
      
      {/* Network image với placeholder */}
      <Image 
        source={{ uri: 'https://picsum.photos/200' }}
        style={styles.networkImage}
        defaultSource={require('./assets/placeholder.png')}
        onLoadStart={() => console.log('Bắt đầu load')}
        onLoad={() => console.log('Load xong')}
        onError={(e) => console.log('Lỗi:', e.nativeEvent.error)}
      />
      
      {/* Image với resizeMode */}
      <Image 
        source={{ uri: 'https://picsum.photos/400/200' }}
        style={styles.resizedImage}
        resizeMode="cover"
      />
      
      {/* Background image */}
      <ImageBackground
        source={require('./assets/background.png')}
        style={styles.backgroundImage}
      >
        <Text style={styles.text}>Văn bản trên nền ảnh</Text>
      </ImageBackground>
    </View>
  );
};

const styles = StyleSheet.create({
  container: {
    flex: 1,
    alignItems: 'center',
  },
  logo: {
    width: 100,
    height: 100,
  },
  networkImage: {
    width: 200,
    height: 200,
    borderRadius: 10,
  },
  resizedImage: {
    width: '100%',
    height: 150,
  },
  backgroundImage: {
    width: '100%',
    height: 200,
    justifyContent: 'center',
    alignItems: 'center',
  },
  text: {
    color: 'white',
    fontSize: 20,
  },
});
```

#### 🎯 Props quan trọng

| Prop | Kiểu | Mô tả |
|------|------|-------|
| `source` | ImageSource | Nguồn ảnh |
| `style` | ImageStyle | Style cho Image |
| `resizeMode` | string | Cách resize ảnh |
| `defaultSource` | ImageSource | Ảnh placeholder (iOS) |
| `onLoad` | function | Callback khi load xong |
| `onError` | function | Callback khi lỗi |
| `blurRadius` | number | Làm mờ ảnh |
| `fadeDuration` | number | Thời gian fade in (Android) |

#### 🔄 resizeMode Options

| Giá trị | Mô tả |
|---------|-------|
| `cover` | Ảnh phủ kín container, có thể bị crop |
| `contain` | Ảnh vừa khít container, có thể có khoảng trống |
| `stretch` | Ảnh bị kéo giãn để phủ kín |
| `repeat` | Ảnh lặp lại (iOS only) |
| `center` | Ảnh giữ nguyên kích thước, căn giữa |

```jsx
// Minh họa resizeMode
<View style={{ flexDirection: 'row', flexWrap: 'wrap' }}>
  {['cover', 'contain', 'stretch', 'center'].map((mode) => (
    <View key={mode} style={{ width: '50%', padding: 5 }}>
      <Text>{mode}</Text>
      <Image 
        source={{ uri: 'https://picsum.photos/400/200' }}
        style={{ width: '100%', height: 100, backgroundColor: '#eee' }}
        resizeMode={mode}
      />
    </View>
  ))}
</View>
```

---

### 2.4 TextInput Component

#### 📖 Khái niệm

`TextInput` cho phép người dùng nhập dữ liệu từ bàn phím.

#### 🔄 So sánh với Native

| Platform | Tương đương |
|----------|-------------|
| iOS | `UITextField` |
| Android | `EditText` |
| Web | `<input>` |

#### 📝 Cú pháp cơ bản

```jsx
import { TextInput, useState, StyleSheet } from 'react-native';

const TextInputExample = () => {
  const [text, setText] = useState('');
  const [password, setPassword] = useState('');
  const [email, setEmail] = useState('');
  
  return (
    <View style={styles.container}>
      {/* Input cơ bản */}
      <TextInput
        style={styles.input}
        value={text}
        onChangeText={setText}
        placeholder="Nhập văn bản..."
        placeholderTextColor="#999"
      />
      
      {/* Password input */}
      <TextInput
        style={styles.input}
        value={password}
        onChangeText={setPassword}
        placeholder="Mật khẩu"
        secureTextEntry={true}
      />
      
      {/* Email input */}
      <TextInput
        style={styles.input}
        value={email}
        onChangeText={setEmail}
        placeholder="Email"
        keyboardType="email-address"
        autoCapitalize="none"
        autoCorrect={false}
      />
      
      {/* Multiline input (TextArea) */}
      <TextInput
        style={[styles.input, styles.textArea]}
        value={text}
        onChangeText={setText}
        placeholder="Mô tả..."
        multiline={true}
        numberOfLines={4}
        textAlignVertical="top"
      />
    </View>
  );
};

const styles = StyleSheet.create({
  container: {
    padding: 16,
  },
  input: {
    height: 48,
    borderWidth: 1,
    borderColor: '#ddd',
    borderRadius: 8,
    paddingHorizontal: 16,
    marginBottom: 12,
    fontSize: 16,
  },
  textArea: {
    height: 120,
    paddingTop: 12,
  },
});
```

#### 🎯 Props quan trọng

| Prop | Kiểu | Mô tả |
|------|------|-------|
| `value` | string | Giá trị hiện tại |
| `onChangeText` | (text: string) => void | Callback khi text thay đổi |
| `placeholder` | string | Text gợi ý |
| `placeholderTextColor` | string | Màu placeholder |
| `secureTextEntry` | boolean | Ẩn text (password) |
| `keyboardType` | string | Loại bàn phím |
| `autoCapitalize` | string | Tự viết hoa |
| `autoCorrect` | boolean | Tự sửa lỗi |
| `autoFocus` | boolean | Tự focus khi mount |
| `maxLength` | number | Số ký tự tối đa |
| `multiline` | boolean | Cho phép nhiều dòng |
| `editable` | boolean | Cho phép edit |
| `returnKeyType` | string | Loại nút Return |
| `onSubmitEditing` | function | Callback khi nhấn Return |
| `onFocus` | function | Callback khi focus |
| `onBlur` | function | Callback khi blur |

#### ⌨️ keyboardType Options

| Giá trị | Mô tả | Platform |
|---------|-------|----------|
| `default` | Bàn phím mặc định | Cả hai |
| `number-pad` | Chỉ số | Cả hai |
| `decimal-pad` | Số với dấu thập phân | Cả hai |
| `numeric` | Số với dấu chấm | Cả hai |
| `email-address` | Có @ và . | Cả hai |
| `phone-pad` | Bàn phím điện thoại | Cả hai |
| `url` | Có .com, / | iOS only |
| `web-search` | Có nút Search | iOS only |
| `visible-password` | Text hiển thị | Android only |

#### 🔤 autoCapitalize Options

| Giá trị | Mô tả |
|---------|-------|
| `none` | Không viết hoa |
| `sentences` | Viết hoa đầu câu |
| `words` | Viết hoa mỗi từ |
| `characters` | Viết hoa tất cả |

#### ↩️ returnKeyType Options

| Giá trị | Mô tả |
|---------|-------|
| `done` | Hoàn tất |
| `go` | Đi |
| `next` | Tiếp theo |
| `search` | Tìm kiếm |
| `send` | Gửi |

#### 💡 Ví dụ Form hoàn chỉnh

```jsx
import { useState, useRef } from 'react';
import { View, TextInput, Button, Alert, StyleSheet } from 'react-native';

const LoginForm = () => {
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');
  const passwordRef = useRef(null);
  
  const handleSubmit = () => {
    if (!email || !password) {
      Alert.alert('Lỗi', 'Vui lòng nhập đầy đủ thông tin');
      return;
    }
    // Xử lý đăng nhập
    console.log('Login:', { email, password });
  };
  
  return (
    <View style={styles.container}>
      <TextInput
        style={styles.input}
        value={email}
        onChangeText={setEmail}
        placeholder="Email"
        keyboardType="email-address"
        autoCapitalize="none"
        autoCorrect={false}
        returnKeyType="next"
        onSubmitEditing={() => passwordRef.current?.focus()}
        blurOnSubmit={false}
      />
      
      <TextInput
        ref={passwordRef}
        style={styles.input}
        value={password}
        onChangeText={setPassword}
        placeholder="Mật khẩu"
        secureTextEntry
        returnKeyType="done"
        onSubmitEditing={handleSubmit}
      />
      
      <Button title="Đăng nhập" onPress={handleSubmit} />
    </View>
  );
};
```

---

### 2.5 ScrollView Component

#### 📖 Khái niệm

`ScrollView` là container cho phép scroll nội dung khi vượt quá kích thước màn hình.

#### ⚠️ Khi nào sử dụng?

| Component | Sử dụng khi |
|-----------|-------------|
| `ScrollView` | Ít dữ liệu, nội dung tĩnh |
| `FlatList` | Danh sách dài, cần tối ưu |
| `SectionList` | Danh sách có phân nhóm |

#### 📝 Cú pháp cơ bản

```jsx
import { ScrollView, View, Text, StyleSheet } from 'react-native';

const ScrollViewExample = () => {
  return (
    <ScrollView 
      style={styles.scrollView}
      contentContainerStyle={styles.contentContainer}
    >
      {[...Array(20)].map((_, index) => (
        <View key={index} style={styles.item}>
          <Text>Item {index + 1}</Text>
        </View>
      ))}
    </ScrollView>
  );
};

const styles = StyleSheet.create({
  scrollView: {
    flex: 1,
  },
  contentContainer: {
    padding: 16,
  },
  item: {
    height: 100,
    backgroundColor: '#f0f0f0',
    marginBottom: 10,
    justifyContent: 'center',
    alignItems: 'center',
    borderRadius: 8,
  },
});
```

#### 🎯 Props quan trọng

| Prop | Kiểu | Mô tả |
|------|------|-------|
| `horizontal` | boolean | Scroll ngang |
| `showsVerticalScrollIndicator` | boolean | Hiện thanh scroll dọc |
| `showsHorizontalScrollIndicator` | boolean | Hiện thanh scroll ngang |
| `pagingEnabled` | boolean | Scroll từng trang |
| `scrollEnabled` | boolean | Cho phép scroll |
| `bounces` | boolean | Hiệu ứng nảy (iOS) |
| `onScroll` | function | Callback khi scroll |
| `refreshControl` | element | Pull to refresh |
| `keyboardDismissMode` | string | Cách ẩn bàn phím |
| `keyboardShouldPersistTaps` | string | Xử lý tap khi có keyboard |
| `stickyHeaderIndices` | array | Index của sticky headers |
| `contentContainerStyle` | ViewStyle | Style cho content |

#### 🔄 Scroll ngang (Horizontal)

```jsx
<ScrollView 
  horizontal={true}
  showsHorizontalScrollIndicator={false}
  pagingEnabled={true}
>
  {images.map((image, index) => (
    <Image 
      key={index}
      source={{ uri: image }}
      style={{ width: screenWidth, height: 200 }}
    />
  ))}
</ScrollView>
```

#### 🔃 Pull to Refresh

```jsx
import { useState, useCallback } from 'react';
import { ScrollView, RefreshControl } from 'react-native';

const RefreshExample = () => {
  const [refreshing, setRefreshing] = useState(false);
  
  const onRefresh = useCallback(async () => {
    setRefreshing(true);
    // Fetch data
    await fetchData();
    setRefreshing(false);
  }, []);
  
  return (
    <ScrollView
      refreshControl={
        <RefreshControl
          refreshing={refreshing}
          onRefresh={onRefresh}
          colors={['#ff0000']} // Android
          tintColor="#ff0000" // iOS
        />
      }
    >
      {/* Content */}
    </ScrollView>
  );
};
```

#### 📍 Scroll to Position

```jsx
import { useRef } from 'react';

const ScrollToExample = () => {
  const scrollViewRef = useRef(null);
  
  const scrollToTop = () => {
    scrollViewRef.current?.scrollTo({ x: 0, y: 0, animated: true });
  };
  
  const scrollToEnd = () => {
    scrollViewRef.current?.scrollToEnd({ animated: true });
  };
  
  return (
    <View style={{ flex: 1 }}>
      <ScrollView ref={scrollViewRef}>
        {/* Content */}
      </ScrollView>
      <Button title="Scroll to Top" onPress={scrollToTop} />
      <Button title="Scroll to End" onPress={scrollToEnd} />
    </View>
  );
};
```

---

### 2.6 Button Component

#### 📖 Khái niệm

`Button` là component hiển thị nút bấm cơ bản theo chuẩn native của từng platform.

#### ⚠️ Hạn chế

- Không thể tùy chỉnh nhiều (màu sắc, font, icon...)
- Khác nhau giữa iOS và Android
- Nên dùng `TouchableOpacity` hoặc `Pressable` nếu cần tùy chỉnh

#### 📝 Cú pháp

```jsx
import { Button, View, Alert } from 'react-native';

const ButtonExample = () => {
  return (
    <View style={{ padding: 16, gap: 10 }}>
      {/* Button cơ bản */}
      <Button 
        title="Nhấn vào đây"
        onPress={() => Alert.alert('Đã nhấn!')}
      />
      
      {/* Button với màu */}
      <Button 
        title="Button màu đỏ"
        onPress={() => {}}
        color="red"
      />
      
      {/* Button bị disable */}
      <Button 
        title="Disabled"
        onPress={() => {}}
        disabled={true}
      />
    </View>
  );
};
```

#### 🎯 Props

| Prop | Kiểu | Mô tả |
|------|------|-------|
| `title` | string | Text hiển thị (bắt buộc) |
| `onPress` | function | Callback khi nhấn (bắt buộc) |
| `color` | string | Màu nền (Android) / màu text (iOS) |
| `disabled` | boolean | Vô hiệu hóa button |
| `accessibilityLabel` | string | Label cho accessibility |

#### 💡 Custom Button với TouchableOpacity

```jsx
import { TouchableOpacity, Text, StyleSheet } from 'react-native';

const CustomButton = ({ title, onPress, style, textStyle, disabled }) => {
  return (
    <TouchableOpacity 
      style={[styles.button, style, disabled && styles.disabled]}
      onPress={onPress}
      activeOpacity={0.7}
      disabled={disabled}
    >
      <Text style={[styles.text, textStyle]}>{title}</Text>
    </TouchableOpacity>
  );
};

const styles = StyleSheet.create({
  button: {
    backgroundColor: '#007AFF',
    paddingVertical: 12,
    paddingHorizontal: 24,
    borderRadius: 8,
    alignItems: 'center',
  },
  text: {
    color: 'white',
    fontSize: 16,
    fontWeight: '600',
  },
  disabled: {
    backgroundColor: '#ccc',
  },
});

// Sử dụng
<CustomButton 
  title="Custom Button" 
  onPress={() => console.log('Pressed')}
  style={{ backgroundColor: 'green' }}
/>
```

#### 💡 Custom Button với Pressable (React Native 0.63+)

```jsx
import { Pressable, Text, StyleSheet } from 'react-native';

const PressableButton = ({ title, onPress }) => {
  return (
    <Pressable 
      style={({ pressed }) => [
        styles.button,
        pressed && styles.pressed,
      ]}
      onPress={onPress}
    >
      {({ pressed }) => (
        <Text style={[styles.text, pressed && styles.textPressed]}>
          {title}
        </Text>
      )}
    </Pressable>
  );
};

const styles = StyleSheet.create({
  button: {
    backgroundColor: '#007AFF',
    padding: 12,
    borderRadius: 8,
  },
  pressed: {
    backgroundColor: '#0056b3',
    transform: [{ scale: 0.98 }],
  },
  text: {
    color: 'white',
    textAlign: 'center',
  },
  textPressed: {
    opacity: 0.8,
  },
});
```

---

### 2.7 Switch Component

#### 📖 Khái niệm

`Switch` là component input dạng boolean (true/false), hiển thị dạng toggle.

#### ⚠️ Controlled Component

Switch là **controlled component**, nghĩa là bạn phải quản lý state và truyền vào:

```jsx
import { useState } from 'react';
import { Switch, View, Text, StyleSheet } from 'react-native';

const SwitchExample = () => {
  const [isEnabled, setIsEnabled] = useState(false);
  
  const toggleSwitch = () => {
    setIsEnabled(previousState => !previousState);
  };
  
  return (
    <View style={styles.container}>
      <Text>Dark Mode: {isEnabled ? 'ON' : 'OFF'}</Text>
      <Switch
        value={isEnabled}
        onValueChange={toggleSwitch}
        trackColor={{ false: '#767577', true: '#81b0ff' }}
        thumbColor={isEnabled ? '#f5dd4b' : '#f4f3f4'}
        ios_backgroundColor="#3e3e3e"
      />
    </View>
  );
};

const styles = StyleSheet.create({
  container: {
    flexDirection: 'row',
    alignItems: 'center',
    justifyContent: 'space-between',
    padding: 16,
  },
});
```

#### 🎯 Props

| Prop | Kiểu | Mô tả |
|------|------|-------|
| `value` | boolean | Trạng thái hiện tại |
| `onValueChange` | (value: boolean) => void | Callback khi thay đổi |
| `disabled` | boolean | Vô hiệu hóa |
| `trackColor` | { false: string, true: string } | Màu track |
| `thumbColor` | string | Màu thumb |
| `ios_backgroundColor` | string | Màu nền iOS |

#### 💡 Settings List với Switch

```jsx
const SettingsScreen = () => {
  const [settings, setSettings] = useState({
    notifications: true,
    darkMode: false,
    autoUpdate: true,
  });
  
  const updateSetting = (key) => {
    setSettings(prev => ({
      ...prev,
      [key]: !prev[key],
    }));
  };
  
  return (
    <View style={styles.container}>
      {Object.entries(settings).map(([key, value]) => (
        <View key={key} style={styles.row}>
          <Text style={styles.label}>
            {key.replace(/([A-Z])/g, ' $1').trim()}
          </Text>
          <Switch
            value={value}
            onValueChange={() => updateSetting(key)}
          />
        </View>
      ))}
    </View>
  );
};
```

---

## 3. LIST VIEWS

### 3.1 FlatList Component

#### 📖 Khái niệm

`FlatList` là component hiển thị danh sách với **hiệu suất cao**, chỉ render các item đang hiển thị trên màn hình.

#### 🔄 So sánh ScrollView vs FlatList

| Tiêu chí | ScrollView | FlatList |
|----------|------------|----------|
| Render | Tất cả cùng lúc | Chỉ item hiển thị |
| Hiệu suất | Thấp với nhiều data | Cao |
| Memory | Cao | Thấp |
| Use case | Ít data, layout phức tạp | Danh sách dài |

#### 📝 Cú pháp cơ bản

```jsx
import { FlatList, View, Text, StyleSheet } from 'react-native';

const DATA = [
  { id: '1', title: 'Item 1' },
  { id: '2', title: 'Item 2' },
  { id: '3', title: 'Item 3' },
  // ...
];

const FlatListExample = () => {
  const renderItem = ({ item, index }) => (
    <View style={styles.item}>
      <Text>{item.title}</Text>
    </View>
  );
  
  return (
    <FlatList
      data={DATA}
      renderItem={renderItem}
      keyExtractor={(item) => item.id}
    />
  );
};

const styles = StyleSheet.create({
  item: {
    padding: 16,
    borderBottomWidth: 1,
    borderBottomColor: '#eee',
  },
});
```

#### 🎯 Props quan trọng

| Prop | Kiểu | Mô tả |
|------|------|-------|
| `data` | array | Mảng dữ liệu |
| `renderItem` | function | Function render mỗi item |
| `keyExtractor` | function | Function lấy key |
| `ItemSeparatorComponent` | component | Separator giữa các item |
| `ListHeaderComponent` | component | Header của list |
| `ListFooterComponent` | component | Footer của list |
| `ListEmptyComponent` | component | Hiển thị khi list rỗng |
| `horizontal` | boolean | Hiển thị ngang |
| `numColumns` | number | Số cột (grid) |
| `onEndReached` | function | Callback khi scroll đến cuối |
| `onEndReachedThreshold` | number | Ngưỡng trigger onEndReached |
| `refreshControl` | element | Pull to refresh |
| `initialNumToRender` | number | Số item render ban đầu |
| `windowSize` | number | Số "màn hình" được render |
| `getItemLayout` | function | Tối ưu scroll (biết trước size) |
| `extraData` | any | Data để trigger re-render |

#### 📝 Ví dụ đầy đủ

```jsx
import { useState, useCallback } from 'react';
import { FlatList, View, Text, Image, RefreshControl, ActivityIndicator, StyleSheet } from 'react-native';

const ProductList = () => {
  const [products, setProducts] = useState([]);
  const [loading, setLoading] = useState(false);
  const [refreshing, setRefreshing] = useState(false);
  const [page, setPage] = useState(1);
  
  // Render mỗi item
  const renderItem = useCallback(({ item }) => (
    <View style={styles.productCard}>
      <Image 
        source={{ uri: item.image }}
        style={styles.productImage}
      />
      <View style={styles.productInfo}>
        <Text style={styles.productName}>{item.name}</Text>
        <Text style={styles.productPrice}>${item.price}</Text>
      </View>
    </View>
  ), []);
  
  // Separator
  const ItemSeparator = () => <View style={styles.separator} />;
  
  // Header
  const ListHeader = () => (
    <View style={styles.header}>
      <Text style={styles.headerText}>Sản phẩm nổi bật</Text>
    </View>
  );
  
  // Footer (Loading more)
  const ListFooter = () => {
    if (!loading) return null;
    return (
      <View style={styles.footer}>
        <ActivityIndicator size="small" />
      </View>
    );
  };
  
  // Empty
  const ListEmpty = () => (
    <View style={styles.empty}>
      <Text>Không có sản phẩm nào</Text>
    </View>
  );
  
  // Pull to refresh
  const onRefresh = async () => {
    setRefreshing(true);
    await fetchProducts(1);
    setPage(1);
    setRefreshing(false);
  };
  
  // Load more (infinite scroll)
  const onEndReached = async () => {
    if (loading) return;
    setLoading(true);
    await fetchProducts(page + 1);
    setPage(prev => prev + 1);
    setLoading(false);
  };
  
  // Key extractor
  const keyExtractor = useCallback((item) => item.id.toString(), []);
  
  // Optimize - biết trước kích thước item
  const getItemLayout = useCallback((data, index) => ({
    length: 100, // height của item
    offset: 100 * index,
    index,
  }), []);
  
  return (
    <FlatList
      data={products}
      renderItem={renderItem}
      keyExtractor={keyExtractor}
      ItemSeparatorComponent={ItemSeparator}
      ListHeaderComponent={ListHeader}
      ListFooterComponent={ListFooter}
      ListEmptyComponent={ListEmpty}
      refreshControl={
        <RefreshControl refreshing={refreshing} onRefresh={onRefresh} />
      }
      onEndReached={onEndReached}
      onEndReachedThreshold={0.5}
      getItemLayout={getItemLayout}
      initialNumToRender={10}
      maxToRenderPerBatch={10}
      windowSize={5}
      removeClippedSubviews={true}
    />
  );
};

const styles = StyleSheet.create({
  productCard: {
    flexDirection: 'row',
    padding: 12,
    backgroundColor: 'white',
  },
  productImage: {
    width: 80,
    height: 80,
    borderRadius: 8,
  },
  productInfo: {
    flex: 1,
    marginLeft: 12,
    justifyContent: 'center',
  },
  productName: {
    fontSize: 16,
    fontWeight: '600',
  },
  productPrice: {
    fontSize: 14,
    color: '#e74c3c',
    marginTop: 4,
  },
  separator: {
    height: 1,
    backgroundColor: '#eee',
  },
  header: {
    padding: 16,
    backgroundColor: '#f5f5f5',
  },
  headerText: {
    fontSize: 18,
    fontWeight: 'bold',
  },
  footer: {
    padding: 16,
    alignItems: 'center',
  },
  empty: {
    flex: 1,
    alignItems: 'center',
    justifyContent: 'center',
    padding: 32,
  },
});
```

#### 🔢 Grid Layout với numColumns

```jsx
<FlatList
  data={products}
  renderItem={renderItem}
  keyExtractor={keyExtractor}
  numColumns={2}
  columnWrapperStyle={styles.row}
/>

const styles = StyleSheet.create({
  row: {
    justifyContent: 'space-between',
    paddingHorizontal: 10,
  },
  gridItem: {
    width: '48%',
    marginVertical: 5,
  },
});
```

---

### 3.2 SectionList Component

#### 📖 Khái niệm

`SectionList` tương tự FlatList nhưng cho phép **phân nhóm dữ liệu** với section header.

#### 📝 Cấu trúc data

```jsx
const DATA = [
  {
    title: 'Trái cây',
    data: ['Táo', 'Cam', 'Chuối'],
  },
  {
    title: 'Rau củ',
    data: ['Cà rốt', 'Bắp cải', 'Cà chua'],
  },
  {
    title: 'Thịt',
    data: ['Thịt bò', 'Thịt heo', 'Thịt gà'],
  },
];
```

#### 📝 Ví dụ cơ bản

```jsx
import { SectionList, View, Text, StyleSheet } from 'react-native';

const SectionListExample = () => {
  return (
    <SectionList
      sections={DATA}
      keyExtractor={(item, index) => item + index}
      renderItem={({ item }) => (
        <View style={styles.item}>
          <Text style={styles.itemText}>{item}</Text>
        </View>
      )}
      renderSectionHeader={({ section: { title } }) => (
        <View style={styles.header}>
          <Text style={styles.headerText}>{title}</Text>
        </View>
      )}
      renderSectionFooter={({ section }) => (
        <Text style={styles.footer}>
          Tổng: {section.data.length} mục
        </Text>
      )}
      SectionSeparatorComponent={() => <View style={styles.sectionSeparator} />}
      ItemSeparatorComponent={() => <View style={styles.itemSeparator} />}
      stickySectionHeadersEnabled={true}
    />
  );
};

const styles = StyleSheet.create({
  header: {
    backgroundColor: '#f5f5f5',
    padding: 12,
  },
  headerText: {
    fontSize: 16,
    fontWeight: 'bold',
  },
  item: {
    padding: 16,
    backgroundColor: 'white',
  },
  itemText: {
    fontSize: 14,
  },
  footer: {
    padding: 8,
    color: '#666',
    textAlign: 'right',
  },
  sectionSeparator: {
    height: 10,
  },
  itemSeparator: {
    height: 1,
    backgroundColor: '#eee',
  },
});
```

#### 🎯 Props đặc biệt của SectionList

| Prop | Kiểu | Mô tả |
|------|------|-------|
| `sections` | array | Mảng sections với data |
| `renderSectionHeader` | function | Render section header |
| `renderSectionFooter` | function | Render section footer |
| `SectionSeparatorComponent` | component | Separator giữa sections |
| `stickySectionHeadersEnabled` | boolean | Header dính khi scroll |

#### 💡 Ví dụ Contact List

```jsx
const CONTACTS = [
  {
    title: 'A',
    data: [
      { id: 1, name: 'An', phone: '0123456789' },
      { id: 2, name: 'Anh', phone: '0987654321' },
    ],
  },
  {
    title: 'B',
    data: [
      { id: 3, name: 'Bình', phone: '0111222333' },
      { id: 4, name: 'Bảo', phone: '0444555666' },
    ],
  },
  // ...
];

const ContactList = () => {
  return (
    <SectionList
      sections={CONTACTS}
      keyExtractor={(item) => item.id.toString()}
      renderItem={({ item }) => (
        <TouchableOpacity style={styles.contactItem}>
          <View style={styles.avatar}>
            <Text style={styles.avatarText}>{item.name[0]}</Text>
          </View>
          <View style={styles.contactInfo}>
            <Text style={styles.contactName}>{item.name}</Text>
            <Text style={styles.contactPhone}>{item.phone}</Text>
          </View>
        </TouchableOpacity>
      )}
      renderSectionHeader={({ section: { title } }) => (
        <View style={styles.sectionHeader}>
          <Text style={styles.sectionHeaderText}>{title}</Text>
        </View>
      )}
      stickySectionHeadersEnabled={true}
    />
  );
};
```

---

## 4. NAVIGATOR

### 4.1 Giới thiệu React Navigation

#### 📦 Cài đặt

```bash
# Core packages
npm install @react-navigation/native

# Dependencies (cho Expo)
npx expo install react-native-screens react-native-safe-area-context

# Stack Navigator
npm install @react-navigation/stack
# hoặc Native Stack (khuyên dùng)
npm install @react-navigation/native-stack

# Bottom Tabs
npm install @react-navigation/bottom-tabs

# Drawer
npm install @react-navigation/drawer
```

### 4.2 Stack Navigator

#### 📖 Khái niệm

- Điều hướng dạng stack (LIFO - Last In First Out)
- Màn hình mới được "đẩy" lên trên
- Quay lại = "pop" màn hình

#### 📝 Cú pháp cơ bản

```jsx
// App.js
import { NavigationContainer } from '@react-navigation/native';
import { createNativeStackNavigator } from '@react-navigation/native-stack';

import HomeScreen from './screens/HomeScreen';
import DetailScreen from './screens/DetailScreen';

const Stack = createNativeStackNavigator();

export default function App() {
  return (
    <NavigationContainer>
      <Stack.Navigator initialRouteName="Home">
        <Stack.Screen 
          name="Home" 
          component={HomeScreen}
          options={{ title: 'Trang chủ' }}
        />
        <Stack.Screen 
          name="Detail" 
          component={DetailScreen}
          options={{ title: 'Chi tiết' }}
        />
      </Stack.Navigator>
    </NavigationContainer>
  );
}
```

#### 🔀 Điều hướng giữa các màn hình

```jsx
// HomeScreen.js
const HomeScreen = ({ navigation }) => {
  return (
    <View style={styles.container}>
      <Button 
        title="Xem chi tiết"
        onPress={() => navigation.navigate('Detail')}
      />
      
      {/* Truyền params */}
      <Button 
        title="Xem sản phẩm 1"
        onPress={() => navigation.navigate('Detail', { 
          productId: 1,
          productName: 'iPhone 15' 
        })}
      />
      
      {/* Push thêm màn hình mới (dù đã có trong stack) */}
      <Button 
        title="Push Detail"
        onPress={() => navigation.push('Detail')}
      />
    </View>
  );
};

// DetailScreen.js
const DetailScreen = ({ navigation, route }) => {
  // Lấy params
  const { productId, productName } = route.params || {};
  
  return (
    <View style={styles.container}>
      <Text>Product ID: {productId}</Text>
      <Text>Product Name: {productName}</Text>
      
      {/* Quay lại */}
      <Button 
        title="Quay lại"
        onPress={() => navigation.goBack()}
      />
      
      {/* Quay về màn hình đầu tiên */}
      <Button 
        title="Về trang chủ"
        onPress={() => navigation.popToTop()}
      />
      
      {/* Reset stack và navigate */}
      <Button 
        title="Reset về Home"
        onPress={() => navigation.reset({
          index: 0,
          routes: [{ name: 'Home' }],
        })}
      />
    </View>
  );
};
```

#### ⚙️ Screen Options

```jsx
<Stack.Navigator
  screenOptions={{
    headerStyle: {
      backgroundColor: '#007AFF',
    },
    headerTintColor: '#fff',
    headerTitleStyle: {
      fontWeight: 'bold',
    },
  }}
>
  <Stack.Screen 
    name="Home" 
    component={HomeScreen}
    options={{
      title: 'Trang chủ',
      headerRight: () => (
        <TouchableOpacity onPress={() => alert('Info')}>
          <Text style={{ color: '#fff', marginRight: 10 }}>Info</Text>
        </TouchableOpacity>
      ),
    }}
  />
  
  <Stack.Screen 
    name="Detail" 
    component={DetailScreen}
    options={({ route }) => ({
      title: route.params?.productName || 'Chi tiết',
      headerBackTitle: 'Quay lại',
    })}
  />
</Stack.Navigator>
```

---

## 5. ANDROID COMPONENTS

### 5.1 DrawerLayoutAndroid

#### 📖 Khái niệm

Menu kéo từ cạnh màn hình, **chỉ hoạt động trên Android**.

```jsx
import { DrawerLayoutAndroid, View, Text, Button } from 'react-native';
import { useRef } from 'react';

const DrawerExample = () => {
  const drawer = useRef(null);
  
  const navigationView = () => (
    <View style={{ flex: 1, backgroundColor: '#fff' }}>
      <Text style={{ margin: 10, fontSize: 15 }}>Menu</Text>
      <Button title="Đóng" onPress={() => drawer.current?.closeDrawer()} />
    </View>
  );
  
  return (
    <DrawerLayoutAndroid
      ref={drawer}
      drawerWidth={300}
      drawerPosition="left"
      renderNavigationView={navigationView}
    >
      <View style={{ flex: 1 }}>
        <Button 
          title="Mở Menu" 
          onPress={() => drawer.current?.openDrawer()} 
        />
      </View>
    </DrawerLayoutAndroid>
  );
};
```

### 5.2 TouchableNativeFeedback

#### 📖 Khái niệm

Hiệu ứng chạm native của Android (ripple effect).

```jsx
import { TouchableNativeFeedback, View, Text, Platform } from 'react-native';

const RippleButton = ({ onPress, title }) => {
  // Chỉ dùng trên Android
  if (Platform.OS === 'android') {
    return (
      <TouchableNativeFeedback
        onPress={onPress}
        background={TouchableNativeFeedback.Ripple('#rgba(0,0,0,0.2)', false)}
      >
        <View style={styles.button}>
          <Text style={styles.text}>{title}</Text>
        </View>
      </TouchableNativeFeedback>
    );
  }
  
  // iOS dùng TouchableOpacity
  return (
    <TouchableOpacity onPress={onPress} style={styles.button}>
      <Text style={styles.text}>{title}</Text>
    </TouchableOpacity>
  );
};
```

---

## 6. iOS COMPONENTS

### 6.1 InputAccessoryView

#### 📖 Khái niệm

Thanh công cụ hiển thị phía trên bàn phím, **chỉ hoạt động trên iOS**.

```jsx
import { InputAccessoryView, TextInput, Button, View } from 'react-native';

const InputAccessoryExample = () => {
  const inputAccessoryViewID = 'uniqueID';
  
  return (
    <View>
      <TextInput
        style={styles.input}
        placeholder="Nhập nội dung..."
        inputAccessoryViewID={inputAccessoryViewID}
      />
      
      <InputAccessoryView nativeID={inputAccessoryViewID}>
        <View style={styles.accessory}>
          <Button title="Done" onPress={() => Keyboard.dismiss()} />
        </View>
      </InputAccessoryView>
    </View>
  );
};
```

### 6.2 SafeAreaView

#### 📖 Khái niệm

Tự động thêm padding để tránh notch, home indicator, và các vùng nguy hiểm khác trên iOS.

```jsx
import { SafeAreaView, View, Text, StyleSheet } from 'react-native';

const SafeAreaExample = () => {
  return (
    <SafeAreaView style={styles.container}>
      <View style={styles.content}>
        <Text>Nội dung an toàn, không bị che bởi notch</Text>
      </View>
    </SafeAreaView>
  );
};

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#fff',
  },
  content: {
    flex: 1,
    padding: 16,
  },
});
```

#### 💡 Cross-Platform SafeArea

Sử dụng `react-native-safe-area-context` để hỗ trợ cả Android:

```jsx
import { SafeAreaProvider, SafeAreaView, useSafeAreaInsets } from 'react-native-safe-area-context';

// Wrap app
const App = () => (
  <SafeAreaProvider>
    <MyApp />
  </SafeAreaProvider>
);

// Sử dụng
const MyScreen = () => {
  const insets = useSafeAreaInsets();
  
  return (
    <View style={{ 
      paddingTop: insets.top,
      paddingBottom: insets.bottom,
      paddingLeft: insets.left,
      paddingRight: insets.right,
    }}>
      <Text>Nội dung</Text>
    </View>
  );
};
```

---

# PHẦN 2: STYLES AND LAYOUT

## 📌 Session 18–24

### 1. Styling Cơ Bản

#### 📖 Khái niệm

- React Native sử dụng **JavaScript** để styling (không phải CSS)
- Tên thuộc tính viết theo **camelCase** (thay vì kebab-case)
- Giá trị số không cần đơn vị (mặc định là density-independent pixels)

#### 🔄 So sánh CSS vs React Native Style

| CSS | React Native |
|-----|--------------|
| `background-color` | `backgroundColor` |
| `font-size` | `fontSize` |
| `border-radius` | `borderRadius` |
| `margin-top` | `marginTop` |
| `10px` | `10` |
| `'10%'` | `'10%'` |

---

### 2. Inline Style & StyleSheet

#### 2.1 Inline Style

```jsx
// Inline style - không khuyến khích
<View style={{ flex: 1, backgroundColor: 'red' }}>
  <Text style={{ fontSize: 16, color: 'white' }}>Hello</Text>
</View>
```

#### 2.2 StyleSheet (Khuyến khích)

```jsx
import { StyleSheet, View, Text } from 'react-native';

const MyComponent = () => {
  return (
    <View style={styles.container}>
      <Text style={styles.text}>Hello</Text>
    </View>
  );
};

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: 'red',
  },
  text: {
    fontSize: 16,
    color: 'white',
  },
});
```

#### 🎯 Lợi ích của StyleSheet.create()

1. **Validation**: Kiểm tra lỗi style ở development
2. **Performance**: Style được tối ưu và cache
3. **Readable**: Code dễ đọc và maintain
4. **Reusable**: Có thể tái sử dụng

#### 2.3 Kết hợp nhiều styles

```jsx
// Mảng styles - style sau ghi đè style trước
<View style={[styles.container, styles.shadow, { marginTop: 10 }]}>
  <Text style={[styles.text, isActive && styles.activeText]}>
    Hello
  </Text>
</View>

const styles = StyleSheet.create({
  container: {
    padding: 16,
  },
  shadow: {
    shadowColor: '#000',
    shadowOffset: { width: 0, height: 2 },
    shadowOpacity: 0.25,
    shadowRadius: 3.84,
    elevation: 5, // Android
  },
  text: {
    color: '#333',
  },
  activeText: {
    color: 'blue',
    fontWeight: 'bold',
  },
});
```

---

### 3. Height & Width

#### 3.1 Fixed Dimensions (Kích thước cố định)

```jsx
<View style={{ width: 100, height: 100, backgroundColor: 'red' }} />

// Ảnh
<Image 
  source={{ uri: 'https://...' }}
  style={{ width: 200, height: 150 }}
/>
```

#### 3.2 Flex Dimensions

```jsx
// flex: 1 - chiếm toàn bộ không gian còn lại
<View style={{ flex: 1 }}>
  <View style={{ flex: 1, backgroundColor: 'red' }} />
  <View style={{ flex: 2, backgroundColor: 'blue' }} />
  <View style={{ flex: 1, backgroundColor: 'green' }} />
</View>
// Red: 25%, Blue: 50%, Green: 25%
```

#### 3.3 Percentage Dimensions

```jsx
<View style={{ width: '100%', height: '50%' }} />

// Chú ý: Percentage phụ thuộc vào component cha
<View style={{ flex: 1 }}>
  <View style={{ width: '80%', height: '30%', backgroundColor: 'red' }} />
</View>
```

#### 🔄 So sánh

| Loại | Mô tả | Use Case |
|------|-------|----------|
| Fixed | Kích thước cố định (px) | Icon, Avatar, Button |
| Flex | Tỷ lệ không gian | Layout chia đều |
| Percentage | % của parent | Responsive layout |

---

### 4. Layout với Flexbox

#### 📖 Khái niệm

React Native sử dụng Flexbox để layout, tương tự CSS Flexbox nhưng có một số khác biệt:

| Khác biệt | CSS | React Native |
|-----------|-----|--------------|
| Default direction | `row` | `column` |
| Default flex | `0 1 auto` | `0` |

#### 4.1 flex

```jsx
<View style={{ flex: 1 }}>
  {/* View này chiếm toàn bộ không gian có thể */}
</View>

<View style={{ flex: 1 }}>
  <View style={{ flex: 1, backgroundColor: 'red' }} />   {/* 25% */}
  <View style={{ flex: 2, backgroundColor: 'blue' }} />  {/* 50% */}
  <View style={{ flex: 1, backgroundColor: 'green' }} /> {/* 25% */}
</View>
```

#### 4.2 flexDirection

Xác định hướng sắp xếp các item con.

```jsx
// column (mặc định) - dọc từ trên xuống
<View style={{ flexDirection: 'column' }}>
  <View style={styles.box} /> {/* Trên */}
  <View style={styles.box} /> {/* Giữa */}
  <View style={styles.box} /> {/* Dưới */}
</View>

// row - ngang từ trái qua phải
<View style={{ flexDirection: 'row' }}>
  <View style={styles.box} /> {/* Trái */}
  <View style={styles.box} /> {/* Giữa */}
  <View style={styles.box} /> {/* Phải */}
</View>

// column-reverse - dọc từ dưới lên
<View style={{ flexDirection: 'column-reverse' }}>
  <View style={styles.box} /> {/* Dưới */}
  <View style={styles.box} /> {/* Giữa */}
  <View style={styles.box} /> {/* Trên */}
</View>

// row-reverse - ngang từ phải qua trái
<View style={{ flexDirection: 'row-reverse' }}>
  <View style={styles.box} /> {/* Phải */}
  <View style={styles.box} /> {/* Giữa */}
  <View style={styles.box} /> {/* Trái */}
</View>
```

#### 4.3 justifyContent

Căn chỉnh theo **main axis** (trục chính - theo flexDirection).

```jsx
// Với flexDirection: 'column' (mặc định)
// justifyContent căn theo chiều DỌC

<View style={{ 
  flex: 1, 
  flexDirection: 'column',
  justifyContent: 'flex-start' // Mặc định - căn trên
}}>
  <View style={styles.box} />
</View>

// flex-start: Căn đầu (trên với column, trái với row)
// flex-end: Căn cuối (dưới với column, phải với row)
// center: Căn giữa
// space-between: Chia đều, item đầu và cuối sát mép
// space-around: Chia đều, có khoảng cách ở 2 đầu (bằng 1/2)
// space-evenly: Chia đều hoàn toàn
```

**Minh họa:**

```
flex-start:      center:         flex-end:
┌─────────┐      ┌─────────┐      ┌─────────┐
│ [item1] │      │         │      │         │
│ [item2] │      │ [item1] │      │         │
│ [item3] │      │ [item2] │      │ [item1] │
│         │      │ [item3] │      │ [item2] │
│         │      │         │      │ [item3] │
└─────────┘      └─────────┘      └─────────┘

space-between:   space-around:   space-evenly:
┌─────────┐      ┌─────────┐      ┌─────────┐
│ [item1] │      │         │      │         │
│         │      │ [item1] │      │ [item1] │
│ [item2] │      │         │      │         │
│         │      │ [item2] │      │ [item2] │
│ [item3] │      │         │      │         │
└─────────┘      │ [item3] │      │ [item3] │
                 │         │      │         │
                 └─────────┘      └─────────┘
```

#### 4.4 alignItems

Căn chỉnh theo **cross axis** (trục phụ - vuông góc với flexDirection).

```jsx
// Với flexDirection: 'column'
// alignItems căn theo chiều NGANG

<View style={{ 
  flex: 1, 
  flexDirection: 'column',
  alignItems: 'stretch' // Mặc định - kéo giãn
}}>
  <View style={styles.box} />
</View>

// stretch: Kéo giãn hết chiều rộng (mặc định)
// flex-start: Căn trái (với column) hoặc căn trên (với row)
// flex-end: Căn phải (với column) hoặc căn dưới (với row)
// center: Căn giữa
// baseline: Căn theo baseline của text
```

#### 4.5 alignSelf

Ghi đè `alignItems` cho một item cụ thể.

```jsx
<View style={{ flexDirection: 'row', alignItems: 'center' }}>
  <View style={styles.box} />
  <View style={[styles.box, { alignSelf: 'flex-start' }]} /> {/* Căn trên */}
  <View style={styles.box} />
</View>
```

#### 4.6 flexWrap

Cho phép items xuống dòng khi không đủ chỗ.

```jsx
<View style={{ 
  flexDirection: 'row', 
  flexWrap: 'wrap' 
}}>
  {items.map(item => (
    <View key={item.id} style={{ width: '33%' }} />
  ))}
</View>

// nowrap (mặc định): Không xuống dòng
// wrap: Xuống dòng
// wrap-reverse: Xuống dòng ngược
```

#### 4.7 gap, rowGap, columnGap

Khoảng cách giữa các items (React Native 0.71+).

```jsx
<View style={{ 
  flexDirection: 'row', 
  flexWrap: 'wrap',
  gap: 10,           // Cả row và column
  // rowGap: 10,     // Chỉ giữa các row
  // columnGap: 10,  // Chỉ giữa các column
}}>
  {items.map(item => <View key={item.id} style={styles.box} />)}
</View>
```

#### 📝 Ví dụ Layout hoàn chỉnh

```jsx
const LayoutExample = () => {
  return (
    <View style={styles.container}>
      {/* Header */}
      <View style={styles.header}>
        <Text style={styles.headerText}>Header</Text>
      </View>
      
      {/* Content */}
      <View style={styles.content}>
        {/* Sidebar */}
        <View style={styles.sidebar}>
          <Text>Sidebar</Text>
        </View>
        
        {/* Main */}
        <View style={styles.main}>
          <Text>Main Content</Text>
        </View>
      </View>
      
      {/* Footer */}
      <View style={styles.footer}>
        <Text style={styles.footerText}>Footer</Text>
      </View>
    </View>
  );
};

const styles = StyleSheet.create({
  container: {
    flex: 1,
  },
  header: {
    height: 60,
    backgroundColor: '#3498db',
    justifyContent: 'center',
    alignItems: 'center',
  },
  headerText: {
    color: 'white',
    fontSize: 18,
    fontWeight: 'bold',
  },
  content: {
    flex: 1,
    flexDirection: 'row',
  },
  sidebar: {
    width: 80,
    backgroundColor: '#ecf0f1',
    padding: 10,
  },
  main: {
    flex: 1,
    backgroundColor: '#fff',
    padding: 16,
  },
  footer: {
    height: 50,
    backgroundColor: '#2c3e50',
    justifyContent: 'center',
    alignItems: 'center',
  },
  footerText: {
    color: 'white',
  },
});
```

---

### 5. Layout Direction

#### LTR vs RTL

```jsx
// LTR (Left-to-Right) - Mặc định
<View style={{ direction: 'ltr' }}>
  <Text>Văn bản từ trái sang phải</Text>
</View>

// RTL (Right-to-Left) - Cho ngôn ngữ Ả Rập, Hebrew...
<View style={{ direction: 'rtl' }}>
  <Text>نص من اليمين إلى اليسار</Text>
</View>
```

#### Sử dụng I18nManager

```jsx
import { I18nManager } from 'react-native';

// Kiểm tra hướng hiện tại
console.log(I18nManager.isRTL); // true hoặc false

// Force RTL
I18nManager.forceRTL(true);
I18nManager.allowRTL(true);
```

---

# PHẦN 3: PLATFORM API

## 📌 Session 25–36

### 1. Platform API

#### 📖 Khái niệm

`Platform` module giúp xác định platform và viết code khác nhau cho mỗi platform.

#### 📝 Cách sử dụng

```jsx
import { Platform, StyleSheet } from 'react-native';

// Kiểm tra platform
console.log(Platform.OS); // 'ios' | 'android' | 'web'
console.log(Platform.Version); // iOS: '14.0' | Android: 30

// Conditional rendering
const MyComponent = () => {
  return (
    <View>
      {Platform.OS === 'ios' ? (
        <Text>Đây là iOS</Text>
      ) : (
        <Text>Đây là Android</Text>
      )}
    </View>
  );
};

// Platform.select()
const styles = StyleSheet.create({
  container: {
    marginTop: Platform.select({
      ios: 20,
      android: 0,
      default: 0,
    }),
    ...Platform.select({
      ios: {
        shadowColor: '#000',
        shadowOffset: { width: 0, height: 2 },
        shadowOpacity: 0.25,
        shadowRadius: 3.84,
      },
      android: {
        elevation: 5,
      },
    }),
  },
});
```

#### 💡 Platform-specific Files

```
// Tự động chọn file theo platform
Button.ios.js    → iOS
Button.android.js → Android
Button.js        → Fallback

// Import bình thường
import Button from './Button';
```

---

### 2. Geolocation API

#### 📦 Cài đặt

```bash
# Expo
npx expo install expo-location

# React Native CLI
npm install @react-native-community/geolocation
```

#### 📝 Sử dụng với Expo

```jsx
import * as Location from 'expo-location';
import { useState, useEffect } from 'react';

const LocationExample = () => {
  const [location, setLocation] = useState(null);
  const [errorMsg, setErrorMsg] = useState(null);
  
  useEffect(() => {
    (async () => {
      // Xin quyền
      let { status } = await Location.requestForegroundPermissionsAsync();
      if (status !== 'granted') {
        setErrorMsg('Không có quyền truy cập vị trí');
        return;
      }
      
      // Lấy vị trí hiện tại
      let location = await Location.getCurrentPositionAsync({
        accuracy: Location.Accuracy.High,
      });
      setLocation(location);
    })();
  }, []);
  
  return (
    <View style={styles.container}>
      {errorMsg ? (
        <Text>{errorMsg}</Text>
      ) : location ? (
        <View>
          <Text>Latitude: {location.coords.latitude}</Text>
          <Text>Longitude: {location.coords.longitude}</Text>
          <Text>Accuracy: {location.coords.accuracy}m</Text>
        </View>
      ) : (
        <Text>Đang lấy vị trí...</Text>
      )}
    </View>
  );
};
```

#### 🔄 Theo dõi vị trí liên tục

```jsx
useEffect(() => {
  let subscription;
  
  const startWatching = async () => {
    subscription = await Location.watchPositionAsync(
      {
        accuracy: Location.Accuracy.High,
        timeInterval: 1000,
        distanceInterval: 10,
      },
      (newLocation) => {
        setLocation(newLocation);
      }
    );
  };
  
  startWatching();
  
  return () => {
    subscription?.remove();
  };
}, []);
```

---

### 3. React Native Maps

#### 📦 Cài đặt

```bash
# Expo
npx expo install react-native-maps

# React Native CLI
npm install react-native-maps
# + Cấu hình native (xem docs)
```

#### 📝 Sử dụng cơ bản

```jsx
import MapView, { Marker, Callout } from 'react-native-maps';

const MapExample = () => {
  const [region, setRegion] = useState({
    latitude: 10.8231,
    longitude: 106.6297,
    latitudeDelta: 0.0922,
    longitudeDelta: 0.0421,
  });
  
  const markers = [
    { id: 1, title: 'Điểm A', coordinate: { latitude: 10.8231, longitude: 106.6297 } },
    { id: 2, title: 'Điểm B', coordinate: { latitude: 10.8300, longitude: 106.6350 } },
  ];
  
  return (
    <View style={styles.container}>
      <MapView
        style={styles.map}
        initialRegion={region}
        onRegionChangeComplete={setRegion}
        showsUserLocation={true}
        showsMyLocationButton={true}
      >
        {markers.map((marker) => (
          <Marker
            key={marker.id}
            coordinate={marker.coordinate}
            title={marker.title}
          >
            <Callout>
              <View>
                <Text>{marker.title}</Text>
              </View>
            </Callout>
          </Marker>
        ))}
      </MapView>
    </View>
  );
};

const styles = StyleSheet.create({
  container: {
    flex: 1,
  },
  map: {
    width: '100%',
    height: '100%',
  },
});
```

#### 🎯 Props quan trọng của MapView

| Prop | Kiểu | Mô tả |
|------|------|-------|
| `initialRegion` | Region | Vùng hiển thị ban đầu |
| `region` | Region | Vùng hiển thị (controlled) |
| `showsUserLocation` | boolean | Hiện vị trí người dùng |
| `showsMyLocationButton` | boolean | Hiện nút vị trí |
| `mapType` | string | Loại bản đồ |
| `onRegionChange` | function | Callback khi đang di chuyển |
| `onRegionChangeComplete` | function | Callback khi di chuyển xong |
| `onPress` | function | Callback khi nhấn vào map |

---

### 4. Image Picker

#### 📦 Cài đặt

```bash
# Expo
npx expo install expo-image-picker

# React Native CLI
npm install react-native-image-picker
```

#### 📝 Sử dụng với Expo

```jsx
import * as ImagePicker from 'expo-image-picker';
import { useState } from 'react';

const ImagePickerExample = () => {
  const [image, setImage] = useState(null);
  
  // Chọn từ thư viện
  const pickImage = async () => {
    // Xin quyền
    const { status } = await ImagePicker.requestMediaLibraryPermissionsAsync();
    if (status !== 'granted') {
      Alert.alert('Lỗi', 'Cần quyền truy cập thư viện ảnh');
      return;
    }
    
    // Mở picker
    let result = await ImagePicker.launchImageLibraryAsync({
      mediaTypes: ImagePicker.MediaTypeOptions.Images,
      allowsEditing: true,
      aspect: [4, 3],
      quality: 1,
    });
    
    if (!result.canceled) {
      setImage(result.assets[0].uri);
    }
  };
  
  // Chụp ảnh từ camera
  const takePhoto = async () => {
    const { status } = await ImagePicker.requestCameraPermissionsAsync();
    if (status !== 'granted') {
      Alert.alert('Lỗi', 'Cần quyền truy cập camera');
      return;
    }
    
    let result = await ImagePicker.launchCameraAsync({
      allowsEditing: true,
      aspect: [4, 3],
      quality: 1,
    });
    
    if (!result.canceled) {
      setImage(result.assets[0].uri);
    }
  };
  
  return (
    <View style={styles.container}>
      <Button title="Chọn từ thư viện" onPress={pickImage} />
      <Button title="Chụp ảnh" onPress={takePhoto} />
      
      {image && (
        <Image source={{ uri: image }} style={styles.image} />
      )}
    </View>
  );
};
```

---

# PHẦN 4: NATIVE MODULES

## 📌 Session 39–42

### 1. Native Module là gì?

#### 📖 Khái niệm

Native Module là code **native (Java/Kotlin/Objective-C/Swift)** được expose ra để JavaScript có thể gọi.

#### 🎯 Khi nào cần dùng?

1. React Native chưa có API cần thiết
2. Cần hiệu năng cao (xử lý hình ảnh, video...)
3. Tích hợp SDK của bên thứ 3
4. Truy cập phần cứng đặc biệt

### 2. Cách tạo Native Module (Tổng quan)

#### 📁 Cấu trúc thư mục

```
MyApp/
├── android/
│   └── app/src/main/java/com/myapp/
│       ├── MyNativeModule.java
│       └── MyNativePackage.java
├── ios/
│   └── MyApp/
│       ├── MyNativeModule.h
│       └── MyNativeModule.m
└── src/
    └── MyNativeModule.js
```

### 3. Ví dụ: Theme Storage Module

#### Android (Java)

```java
// android/app/src/main/java/com/myapp/ThemeModule.java
package com.myapp;

import android.content.Context;
import android.content.SharedPreferences;
import com.facebook.react.bridge.ReactApplicationContext;
import com.facebook.react.bridge.ReactContextBaseJavaModule;
import com.facebook.react.bridge.ReactMethod;
import com.facebook.react.bridge.Promise;

public class ThemeModule extends ReactContextBaseJavaModule {
    private static final String PREFS_NAME = "ThemePrefs";
    private static final String THEME_KEY = "theme";

    ThemeModule(ReactApplicationContext context) {
        super(context);
    }

    @Override
    public String getName() {
        return "ThemeModule";
    }

    @ReactMethod
    public void setTheme(String theme, Promise promise) {
        try {
            SharedPreferences prefs = getReactApplicationContext()
                .getSharedPreferences(PREFS_NAME, Context.MODE_PRIVATE);
            prefs.edit().putString(THEME_KEY, theme).apply();
            promise.resolve(true);
        } catch (Exception e) {
            promise.reject("ERROR", e);
        }
    }

    @ReactMethod
    public void getTheme(Promise promise) {
        try {
            SharedPreferences prefs = getReactApplicationContext()
                .getSharedPreferences(PREFS_NAME, Context.MODE_PRIVATE);
            String theme = prefs.getString(THEME_KEY, "system");
            promise.resolve(theme);
        } catch (Exception e) {
            promise.reject("ERROR", e);
        }
    }
}
```

#### iOS (Objective-C)

```objective-c
// ios/MyApp/ThemeModule.h
#import <React/RCTBridgeModule.h>

@interface ThemeModule : NSObject <RCTBridgeModule>
@end

// ios/MyApp/ThemeModule.m
#import "ThemeModule.h"

@implementation ThemeModule

RCT_EXPORT_MODULE();

RCT_EXPORT_METHOD(setTheme:(NSString *)theme
                  resolver:(RCTPromiseResolveBlock)resolve
                  rejecter:(RCTPromiseRejectBlock)reject)
{
    @try {
        [[NSUserDefaults standardUserDefaults] setObject:theme forKey:@"theme"];
        resolve(@YES);
    }
    @catch (NSException *exception) {
        reject(@"ERROR", exception.reason, nil);
    }
}

RCT_EXPORT_METHOD(getTheme:(RCTPromiseResolveBlock)resolve
                  rejecter:(RCTPromiseRejectBlock)reject)
{
    @try {
        NSString *theme = [[NSUserDefaults standardUserDefaults] stringForKey:@"theme"];
        resolve(theme ?: @"system");
    }
    @catch (NSException *exception) {
        reject(@"ERROR", exception.reason, nil);
    }
}

@end
```

#### JavaScript Wrapper

```jsx
// src/ThemeModule.js
import { NativeModules } from 'react-native';

const { ThemeModule } = NativeModules;

export const setTheme = async (theme) => {
  return await ThemeModule.setTheme(theme);
};

export const getTheme = async () => {
  return await ThemeModule.getTheme();
};
```

#### Sử dụng trong Component

```jsx
import { setTheme, getTheme } from './ThemeModule';

const ThemeSettings = () => {
  const [theme, setCurrentTheme] = useState('system');
  
  useEffect(() => {
    loadTheme();
  }, []);
  
  const loadTheme = async () => {
    const savedTheme = await getTheme();
    setCurrentTheme(savedTheme);
  };
  
  const handleThemeChange = async (newTheme) => {
    await setTheme(newTheme);
    setCurrentTheme(newTheme);
  };
  
  return (
    <View>
      {['light', 'dark', 'system'].map((t) => (
        <TouchableOpacity 
          key={t}
          onPress={() => handleThemeChange(t)}
          style={[styles.option, theme === t && styles.selected]}
        >
          <Text>{t}</Text>
        </TouchableOpacity>
      ))}
    </View>
  );
};
```

### 4. Event Emitter

Phát sự kiện từ Native sang JavaScript.

```jsx
// JavaScript
import { NativeEventEmitter, NativeModules } from 'react-native';

const { ThemeModule } = NativeModules;
const eventEmitter = new NativeEventEmitter(ThemeModule);

useEffect(() => {
  const subscription = eventEmitter.addListener(
    'onThemeChange',
    (event) => {
      console.log('Theme changed:', event.theme);
      setCurrentTheme(event.theme);
    }
  );
  
  return () => subscription.remove();
}, []);
```

---

# PHẦN 5: STORING DATA & NAVIGATOR

## 📌 Session 49–51

### 1. Data Management

#### 1.1 Local State với useState

```jsx
const [items, setItems] = useState([]);

// Thêm item
const addItem = (item) => {
  setItems(prev => [...prev, item]);
};

// Xóa item
const removeItem = (id) => {
  setItems(prev => prev.filter(item => item.id !== id));
};

// Cập nhật item
const updateItem = (id, newData) => {
  setItems(prev => prev.map(item => 
    item.id === id ? { ...item, ...newData } : item
  ));
};
```

#### 1.2 AsyncStorage

Lưu trữ key-value đơn giản, bất đồng bộ.

```bash
# Cài đặt
npx expo install @react-native-async-storage/async-storage
```

```jsx
import AsyncStorage from '@react-native-async-storage/async-storage';

// Lưu dữ liệu
const storeData = async (key, value) => {
  try {
    const jsonValue = JSON.stringify(value);
    await AsyncStorage.setItem(key, jsonValue);
  } catch (e) {
    console.error('Lỗi lưu dữ liệu:', e);
  }
};

// Đọc dữ liệu
const getData = async (key) => {
  try {
    const jsonValue = await AsyncStorage.getItem(key);
    return jsonValue != null ? JSON.parse(jsonValue) : null;
  } catch (e) {
    console.error('Lỗi đọc dữ liệu:', e);
    return null;
  }
};

// Xóa dữ liệu
const removeData = async (key) => {
  try {
    await AsyncStorage.removeItem(key);
  } catch (e) {
    console.error('Lỗi xóa dữ liệu:', e);
  }
};

// Xóa tất cả
const clearAll = async () => {
  try {
    await AsyncStorage.clear();
  } catch (e) {
    console.error('Lỗi xóa tất cả:', e);
  }
};
```

---

### 2. useReducer Hook

#### 📖 Khi nào dùng useReducer?

- State phức tạp với nhiều sub-values
- State phụ thuộc vào state trước đó
- Muốn tách logic xử lý state ra khỏi component
- Phù hợp cho Todo App, Shopping Cart, Form phức tạp...

#### 📝 Cú pháp

```jsx
const [state, dispatch] = useReducer(reducer, initialState);
```

#### 💡 Ví dụ Todo App

```jsx
import { useReducer } from 'react';

// Initial state
const initialState = {
  todos: [],
  filter: 'all', // 'all' | 'active' | 'completed'
};

// Action types
const ACTIONS = {
  ADD_TODO: 'ADD_TODO',
  TOGGLE_TODO: 'TOGGLE_TODO',
  DELETE_TODO: 'DELETE_TODO',
  EDIT_TODO: 'EDIT_TODO',
  SET_FILTER: 'SET_FILTER',
  CLEAR_COMPLETED: 'CLEAR_COMPLETED',
};

// Reducer function
function todoReducer(state, action) {
  switch (action.type) {
    case ACTIONS.ADD_TODO:
      return {
        ...state,
        todos: [
          ...state.todos,
          {
            id: Date.now(),
            text: action.payload,
            completed: false,
          },
        ],
      };
      
    case ACTIONS.TOGGLE_TODO:
      return {
        ...state,
        todos: state.todos.map(todo =>
          todo.id === action.payload
            ? { ...todo, completed: !todo.completed }
            : todo
        ),
      };
      
    case ACTIONS.DELETE_TODO:
      return {
        ...state,
        todos: state.todos.filter(todo => todo.id !== action.payload),
      };
      
    case ACTIONS.EDIT_TODO:
      return {
        ...state,
        todos: state.todos.map(todo =>
          todo.id === action.payload.id
            ? { ...todo, text: action.payload.text }
            : todo
        ),
      };
      
    case ACTIONS.SET_FILTER:
      return {
        ...state,
        filter: action.payload,
      };
      
    case ACTIONS.CLEAR_COMPLETED:
      return {
        ...state,
        todos: state.todos.filter(todo => !todo.completed),
      };
      
    default:
      return state;
  }
}

// Component
const TodoApp = () => {
  const [state, dispatch] = useReducer(todoReducer, initialState);
  const [inputText, setInputText] = useState('');
  
  // Filter todos
  const filteredTodos = state.todos.filter(todo => {
    if (state.filter === 'active') return !todo.completed;
    if (state.filter === 'completed') return todo.completed;
    return true;
  });
  
  // Handlers
  const handleAddTodo = () => {
    if (inputText.trim()) {
      dispatch({ type: ACTIONS.ADD_TODO, payload: inputText.trim() });
      setInputText('');
    }
  };
  
  const handleToggle = (id) => {
    dispatch({ type: ACTIONS.TOGGLE_TODO, payload: id });
  };
  
  const handleDelete = (id) => {
    dispatch({ type: ACTIONS.DELETE_TODO, payload: id });
  };
  
  return (
    <View style={styles.container}>
      {/* Input */}
      <View style={styles.inputContainer}>
        <TextInput
          style={styles.input}
          value={inputText}
          onChangeText={setInputText}
          placeholder="Thêm công việc..."
          onSubmitEditing={handleAddTodo}
        />
        <TouchableOpacity style={styles.addButton} onPress={handleAddTodo}>
          <Text style={styles.addButtonText}>+</Text>
        </TouchableOpacity>
      </View>
      
      {/* Filters */}
      <View style={styles.filters}>
        {['all', 'active', 'completed'].map(filter => (
          <TouchableOpacity
            key={filter}
            style={[
              styles.filterButton,
              state.filter === filter && styles.filterButtonActive,
            ]}
            onPress={() => dispatch({ type: ACTIONS.SET_FILTER, payload: filter })}
          >
            <Text style={state.filter === filter && styles.filterTextActive}>
              {filter.charAt(0).toUpperCase() + filter.slice(1)}
            </Text>
          </TouchableOpacity>
        ))}
      </View>
      
      {/* Todo List */}
      <FlatList
        data={filteredTodos}
        keyExtractor={item => item.id.toString()}
        renderItem={({ item }) => (
          <View style={styles.todoItem}>
            <TouchableOpacity
              style={styles.checkbox}
              onPress={() => handleToggle(item.id)}
            >
              {item.completed && <Text>✓</Text>}
            </TouchableOpacity>
            <Text style={[
              styles.todoText,
              item.completed && styles.todoTextCompleted,
            ]}>
              {item.text}
            </Text>
            <TouchableOpacity onPress={() => handleDelete(item.id)}>
              <Text style={styles.deleteButton}>✕</Text>
            </TouchableOpacity>
          </View>
        )}
      />
      
      {/* Footer */}
      <View style={styles.footer}>
        <Text>{state.todos.filter(t => !t.completed).length} items left</Text>
        <TouchableOpacity
          onPress={() => dispatch({ type: ACTIONS.CLEAR_COMPLETED })}
        >
          <Text>Clear completed</Text>
        </TouchableOpacity>
      </View>
    </View>
  );
};
```

---

### 3. Navigation

#### 3.1 Stack Navigator

(Đã trình bày ở Phần 1)

#### 3.2 Bottom Tabs Navigator

```bash
npm install @react-navigation/bottom-tabs
```

```jsx
import { createBottomTabNavigator } from '@react-navigation/bottom-tabs';
import { Ionicons } from '@expo/vector-icons';

const Tab = createBottomTabNavigator();

const TabNavigator = () => {
  return (
    <Tab.Navigator
      screenOptions={({ route }) => ({
        tabBarIcon: ({ focused, color, size }) => {
          let iconName;
          
          if (route.name === 'Home') {
            iconName = focused ? 'home' : 'home-outline';
          } else if (route.name === 'Search') {
            iconName = focused ? 'search' : 'search-outline';
          } else if (route.name === 'Profile') {
            iconName = focused ? 'person' : 'person-outline';
          }
          
          return <Ionicons name={iconName} size={size} color={color} />;
        },
        tabBarActiveTintColor: '#007AFF',
        tabBarInactiveTintColor: 'gray',
      })}
    >
      <Tab.Screen name="Home" component={HomeScreen} />
      <Tab.Screen name="Search" component={SearchScreen} />
      <Tab.Screen 
        name="Profile" 
        component={ProfileScreen}
        options={{ tabBarBadge: 3 }}
      />
    </Tab.Navigator>
  );
};
```

#### 3.3 Drawer Navigator

```bash
npm install @react-navigation/drawer
npx expo install react-native-gesture-handler react-native-reanimated
```

```jsx
import { createDrawerNavigator } from '@react-navigation/drawer';

const Drawer = createDrawerNavigator();

const DrawerNavigator = () => {
  return (
    <Drawer.Navigator
      screenOptions={{
        drawerStyle: {
          backgroundColor: '#fff',
          width: 240,
        },
        drawerLabelStyle: {
          fontSize: 16,
        },
      }}
    >
      <Drawer.Screen 
        name="Home" 
        component={HomeScreen}
        options={{
          drawerIcon: ({ color }) => (
            <Ionicons name="home" size={22} color={color} />
          ),
        }}
      />
      <Drawer.Screen 
        name="Settings" 
        component={SettingsScreen}
        options={{
          drawerIcon: ({ color }) => (
            <Ionicons name="settings" size={22} color={color} />
          ),
        }}
      />
    </Drawer.Navigator>
  );
};
```

#### 3.4 Nesting Navigators

```jsx
const App = () => {
  return (
    <NavigationContainer>
      <Stack.Navigator>
        {/* Auth screens */}
        <Stack.Screen 
          name="Auth" 
          component={AuthNavigator}
          options={{ headerShown: false }}
        />
        
        {/* Main app (tabs + drawer) */}
        <Stack.Screen 
          name="Main" 
          component={MainNavigator}
          options={{ headerShown: false }}
        />
      </Stack.Navigator>
    </NavigationContainer>
  );
};

// Auth Navigator
const AuthNavigator = () => (
  <Stack.Navigator>
    <Stack.Screen name="Login" component={LoginScreen} />
    <Stack.Screen name="Register" component={RegisterScreen} />
  </Stack.Navigator>
);

// Main Navigator (Drawer chứa Tabs)
const MainNavigator = () => (
  <Drawer.Navigator>
    <Drawer.Screen name="HomeTabs" component={TabNavigator} />
    <Drawer.Screen name="Settings" component={SettingsScreen} />
  </Drawer.Navigator>
);

// Tab Navigator
const TabNavigator = () => (
  <Tab.Navigator>
    <Tab.Screen name="Home" component={HomeStackNavigator} />
    <Tab.Screen name="Profile" component={ProfileScreen} />
  </Tab.Navigator>
);

// Home Stack (trong tab)
const HomeStackNavigator = () => (
  <Stack.Navigator>
    <Stack.Screen name="HomeList" component={HomeScreen} />
    <Stack.Screen name="Detail" component={DetailScreen} />
  </Stack.Navigator>
);
```

---

### 4. React Navigation Hooks

#### 4.1 useNavigation

Truy cập navigation object từ bất kỳ đâu.

```jsx
import { useNavigation } from '@react-navigation/native';

const MyButton = () => {
  const navigation = useNavigation();
  
  return (
    <Button 
      title="Go to Details"
      onPress={() => navigation.navigate('Detail')}
    />
  );
};
```

#### 4.2 useRoute

Truy cập route params.

```jsx
import { useRoute } from '@react-navigation/native';

const DetailScreen = () => {
  const route = useRoute();
  const { productId, productName } = route.params;
  
  return (
    <View>
      <Text>Product: {productName}</Text>
    </View>
  );
};
```

#### 4.3 useFocusEffect

Chạy code khi screen được focus.

```jsx
import { useFocusEffect } from '@react-navigation/native';
import { useCallback } from 'react';

const ProfileScreen = () => {
  useFocusEffect(
    useCallback(() => {
      // Chạy khi screen focus
      console.log('Screen focused');
      fetchUserData();
      
      return () => {
        // Cleanup khi screen blur
        console.log('Screen blurred');
      };
    }, [])
  );
  
  return <View>...</View>;
};
```

#### 4.4 useIsFocused

Kiểm tra screen có đang được focus không.

```jsx
import { useIsFocused } from '@react-navigation/native';

const CameraScreen = () => {
  const isFocused = useIsFocused();
  
  // Chỉ chạy camera khi screen focus
  if (!isFocused) {
    return <View />;
  }
  
  return <Camera style={{ flex: 1 }} />;
};
```

---

# 📋 TỔNG KẾT

## Checklist ôn tập

### Core Components
- [ ] View, Text, Image
- [ ] TextInput, Button, Switch
- [ ] ScrollView, FlatList, SectionList

### Styling & Layout
- [ ] StyleSheet.create()
- [ ] Flexbox (flexDirection, justifyContent, alignItems)
- [ ] Fixed, Flex, Percentage dimensions

### Navigation
- [ ] Stack Navigator
- [ ] Bottom Tabs Navigator
- [ ] Drawer Navigator
- [ ] Navigation hooks (useNavigation, useRoute, useFocusEffect)

### Platform APIs
- [ ] Platform module
- [ ] Geolocation
- [ ] Maps
- [ ] Image Picker

### Data Management
- [ ] useState, useReducer
- [ ] AsyncStorage
- [ ] API fetching

### Native Modules
- [ ] Khái niệm và use cases
- [ ] Event Emitter

---

## 📚 Tài liệu tham khảo

1. [React Native Official Docs](https://reactnative.dev/docs/getting-started)
2. [React Navigation Docs](https://reactnavigation.org/docs/getting-started)
3. [Expo Documentation](https://docs.expo.dev/)
4. [React Native Maps](https://github.com/react-native-maps/react-native-maps)

---

> **Ghi chú**: Tài liệu này được soạn đầy đủ theo nội dung slide môn học React Native, phù hợp để ôn thi, làm bài tập, đồ án và viết báo cáo.
