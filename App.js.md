1. Create a components folder in the project directory.
2. Create a file called `Header.js`
```
import React from 'react';
import { StyleSheet, Text, View } from 'react-native';

export default function Header(){
    return(
        <View style={styles.header}>
            <Text style={styles.title}>Title</Text>
        </View>
    )
}

const styles = StyleSheet.create({
    header:{
        height: 90,
        justifyContent: 'center',
        width: '100%',
        backgroundColor: '#89cff0'
    },
    title:{
        textAlign: 'center',
        fontSize: 20,
        fontWeight: 'bold'
    }

})
```
3. Import `Header.js` into `App.js`
```
import { StyleSheet, Text, View } from 'react-native';
import Header from './components/Header';

export default function App() {
  return (
    <View style={styles.main}>
      <Header />
    </View>
  );
}

const styles = StyleSheet.create({
  main: {
    height: '100%',
  },
});
```