技術書典5で配布したバージョンの正誤表です。

# P8

```diff
- ここまでの使い方であれば Butter Knife と同じですが、筆者は Data Binding よりも安全に View を扱うことができると考えています。
+ ここまでの使い方であれば Butter Knife と同じですが、筆者は Data Binding はより安全に View を扱うことができると考えています。
```

# P26

```diff
- この View を ListView の中で使うために　MainActivity.kt setContentView ではなく、 inflate を使っています。
+ この View を ListView の中で使うために setContentView ではなく、 inflate を使っています。
```

# P33
Typoではありませんが、 AndroidX に対応するには以下のように変更してください。

```diff
- <android.support.v7.widget.RecyclerView
+ <androidx.recyclerview.widget.RecyclerView
    android:id="@+id/recycler_view"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context=".MainActivity">
- </android.support.v7.widget.RecyclerView>
+ </androidx.recyclerview.widget.RecyclerView>
  

```

# P62-63
Typoではありませんが、 AndroidX に対応するには以下のように変更してください。

```diff
- implementation 'com.android.support:cardview-v7:27.1.1'
- implementation 'com.android.support:recyclerview-v7:27.1.1'
- implementation 'com.android.support:support-v4:27.1.1'
+ implementation 'androidx.appcompat:appcompat:1.0.0'
+ implementation 'androidx.cardview:cardview:1.0.0'
+ implementation 'androidx.recyclerview:recyclerview:1.0.0'
```

# P66
Typoではありませんが、 AndroidX に対応するには以下のように変更してください。

```diff
- <android.support.v7.widget.RecyclerView
+ <androidx.recyclerview.widget.RecyclerView
```

