# OpenChair – Expo React Native App

---

## 📁 Folder Structure

```
openchair/
├── app/                        # All screens (Expo Router reads this folder)
│   ├── _layout.tsx             # Root layout – handles auth routing
│   ├── onboarding.tsx          # First-launch onboarding screen
│   ├── (auth)/                 # Screens only shown when logged OUT
│   │   ├── _layout.tsx
│   │   ├── login.tsx
│   │   └── signup.tsx
│   └── (tabs)/                 # Screens shown when logged IN (bottom tabs)
│       ├── _layout.tsx
│       ├── index.tsx           # Home – browse stylists
│       ├── bookings.tsx        # My bookings
│       └── profile.tsx         # User profile
├── components/                 # Reusable UI pieces
│   ├── Button.tsx
│   ├── Input.tsx
│   ├── Avatar.tsx
│   └── StylistCard.tsx
├── lib/                        # App logic / external services
│   ├── supabase.ts             # Supabase client setup
│   └── types.ts                # TypeScript type definitions
├── constants/
│   └── colors.ts               # App color palette
├── hooks/
│   └── useAuth.ts              # Auth state hook
├── assets/                     # Images, fonts, icons
├── .env.example                # Environment variable template
├── app.json                    # Expo app config
├── tsconfig.json
└── package.json
```

---

## 📄 FILE: `.env.example`

```env
# Copy this file to .env and fill in your values
# Get these from your Supabase project dashboard → Settings → API

EXPO_PUBLIC_SUPABASE_URL=https://your-project-id.supabase.co
EXPO_PUBLIC_SUPABASE_ANON_KEY=your-anon-key-here
```

---

## 📄 FILE: `constants/colors.ts`

```typescript
// All the colors used throughout the app.
// Change these to restyle the whole app at once.

const colors = {
  // Primary brand color
  teal: '#3EE8D4',
  tealFaint: 'rgba(62, 232, 212, 0.1)',

  // Accent colors
  rose: '#F4848A',
  gold: '#D4A84B',
  sage: '#5AE89A',
  purple: '#9B8EC4',

  // Background
  background: '#0A0A1A',
  card: 'rgba(255, 255, 255, 0.06)',

  // Text
  textPrimary: '#F0EDF8',
  textSecondary: 'rgba(240, 237, 248, 0.6)',
  textMuted: 'rgba(240, 237, 248, 0.35)',

  // Borders
  border: 'rgba(255, 255, 255, 0.12)',

  // Status
  error: '#F4848A',
  success: '#5AE89A',
};

export default colors;
```

---

## 📄 FILE: `lib/types.ts`

```typescript
// TypeScript types describe the shape of your data.
// Think of them as contracts – if your data doesn't match, TypeScript warns you.

export type UserRole = 'client' | 'stylist';

// A user account (stored in Supabase auth)
export interface User {
  id: string;
  email: string;
  role: UserRole;
  full_name: string;
  avatar_url?: string;
  created_at: string;
}

// A stylist's profile (stored in Supabase database)
export interface Stylist {
  id: string;
  user_id: string;
  full_name: string;
  specialty: string;
  bio: string;
  rating: number;
  review_count: number;
  distance_miles: number;
  starting_price: number;
  is_active: boolean;
  is_mobile: boolean;      // can travel to client
  travel_fee: number;
  avatar_url?: string;
}

// A service a stylist offers
export interface Service {
  id: string;
  stylist_id: string;
  name: string;
  price: number;
  duration_estimate: string;  // e.g. "1–2 hrs"
  category: string;           // e.g. "Braids"
}

// A booking between a client and stylist
export interface Booking {
  id: string;
  client_id: string;
  stylist_id: string;
  service_id: string;
  service_name: string;
  status: 'pending' | 'accepted' | 'confirmed' | 'completed' | 'cancelled';
  mode: 'come-to-me' | 'come-to-stylist';
  client_address?: string;
  booking_fee_paid: boolean;
  created_at: string;
}
```

---

## 📄 FILE: `lib/supabase.ts`

```typescript
// This file sets up the connection to your Supabase backend.
// Supabase handles authentication, database, and storage for you.

import { createClient } from '@supabase/supabase-js';
import AsyncStorage from '@react-native-async-storage/async-storage';

// These values come from your .env file.
// EXPO_PUBLIC_ prefix means Expo will expose them to the app.
const supabaseUrl = process.env.EXPO_PUBLIC_SUPABASE_URL!;
const supabaseAnonKey = process.env.EXPO_PUBLIC_SUPABASE_ANON_KEY!;

// Create the Supabase client.
// AsyncStorage keeps the user logged in even after closing the app.
export const supabase = createClient(supabaseUrl, supabaseAnonKey, {
  auth: {
    storage: AsyncStorage,
    autoRefreshToken: true,   // auto-renew login sessions
    persistSession: true,     // keep user logged in
    detectSessionInUrl: false, // not needed for native apps
  },
});
```

---

## 📄 FILE: `hooks/useAuth.ts`

```typescript
// A custom hook that gives any screen easy access to the current user.
// "Hook" = a reusable piece of logic you can plug into any component.

import { useEffect, useState } from 'react';
import { Session } from '@supabase/supabase-js';
import { supabase } from '@/lib/supabase';

export function useAuth() {
  // session = the logged-in user's data. null = not logged in.
  const [session, setSession] = useState<Session | null>(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    // Check if someone is already logged in when the app opens
    supabase.auth.getSession().then(({ data: { session } }) => {
      setSession(session);
      setLoading(false);
    });

    // Listen for login / logout events and update state automatically
    const { data: { subscription } } = supabase.auth.onAuthStateChange(
      (_event, session) => {
        setSession(session);
      }
    );

    // Cleanup: stop listening when the component unmounts
    return () => subscription.unsubscribe();
  }, []);

  return {
    session,          // the current session object
    user: session?.user ?? null,  // shortcut to the user
    loading,          // true while we're checking auth status
    isLoggedIn: !!session,        // simple boolean
  };
}
```

---

## 📄 FILE: `components/Button.tsx`

```typescript
// A reusable button component.
// Instead of styling buttons on every screen, we do it once here.

import React from 'react';
import {
  TouchableOpacity,
  Text,
  StyleSheet,
  ActivityIndicator,
  ViewStyle,
} from 'react-native';
import colors from '@/constants/colors';

// Props = the options you can pass into this component
interface ButtonProps {
  title: string;
  onPress: () => void;
  variant?: 'primary' | 'secondary' | 'danger';
  loading?: boolean;       // shows a spinner when true
  disabled?: boolean;
  style?: ViewStyle;
}

export default function Button({
  title,
  onPress,
  variant = 'primary',
  loading = false,
  disabled = false,
  style,
}: ButtonProps) {
  // Pick styles based on which variant was requested
  const buttonStyle = [
    styles.base,
    variant === 'primary' && styles.primary,
    variant === 'secondary' && styles.secondary,
    variant === 'danger' && styles.danger,
    (disabled || loading) && styles.disabled,
    style,
  ];

  const textStyle = [
    styles.text,
    variant === 'primary' && styles.textPrimary,
    variant === 'secondary' && styles.textSecondary,
    variant === 'danger' && styles.textDanger,
  ];

  return (
    <TouchableOpacity
      style={buttonStyle}
      onPress={onPress}
      disabled={disabled || loading}
      activeOpacity={0.8}
    >
      {loading ? (
        // Show spinner while loading
        <ActivityIndicator
          color={variant === 'primary' ? '#0A0A1A' : colors.teal}
          size="small"
        />
      ) : (
        <Text style={textStyle}>{title}</Text>
      )}
    </TouchableOpacity>
  );
}

const styles = StyleSheet.create({
  base: {
    borderRadius: 100,      // makes it a pill shape
    paddingVertical: 14,
    paddingHorizontal: 24,
    alignItems: 'center',
    justifyContent: 'center',
  },
  primary: {
    backgroundColor: colors.teal,
  },
  secondary: {
    backgroundColor: 'rgba(255,255,255,0.07)',
    borderWidth: 1,
    borderColor: colors.border,
  },
  danger: {
    backgroundColor: 'rgba(244,132,138,0.12)',
    borderWidth: 1,
    borderColor: 'rgba(244,132,138,0.3)',
  },
  disabled: {
    opacity: 0.4,
  },
  text: {
    fontSize: 14,
    fontWeight: '600',
    letterSpacing: 0.5,
  },
  textPrimary: {
    color: '#0A0A1A',   // dark text on teal background
  },
  textSecondary: {
    color: colors.textSecondary,
  },
  textDanger: {
    color: colors.rose,
  },
});
```

---

## 📄 FILE: `components/Input.tsx`

```typescript
// A reusable text input component with a label and error state.

import React, { useState } from 'react';
import { View, Text, TextInput, StyleSheet, TextInputProps } from 'react-native';
import colors from '@/constants/colors';

interface InputProps extends TextInputProps {
  label: string;
  error?: string;     // if set, shows red error text below the input
}

export default function Input({ label, error, ...props }: InputProps) {
  // Track whether this input is focused (being typed in)
  const [focused, setFocused] = useState(false);

  return (
    <View style={styles.container}>
      {/* Label above the input */}
      <Text style={styles.label}>{label}</Text>

      {/* The actual text field */}
      <TextInput
        style={[
          styles.input,
          focused && styles.inputFocused,  // glow when focused
          error && styles.inputError,       // red border when there's an error
        ]}
        placeholderTextColor={colors.textMuted}
        onFocus={() => setFocused(true)}
        onBlur={() => setFocused(false)}
        {...props}  // pass through any other TextInput props
      />

      {/* Error message – only shows if error prop is provided */}
      {error && <Text style={styles.errorText}>{error}</Text>}
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    marginBottom: 16,
  },
  label: {
    fontSize: 11,
    fontWeight: '600',
    color: colors.textMuted,
    letterSpacing: 1,
    textTransform: 'uppercase',
    marginBottom: 6,
  },
  input: {
    backgroundColor: 'rgba(0,0,0,0.3)',
    borderWidth: 1,
    borderColor: colors.border,
    borderRadius: 12,
    padding: 14,
    fontSize: 14,
    color: colors.textPrimary,
  },
  inputFocused: {
    borderColor: colors.teal,
  },
  inputError: {
    borderColor: colors.rose,
  },
  errorText: {
    color: colors.rose,
    fontSize: 12,
    marginTop: 4,
  },
});
```

---

## 📄 FILE: `components/Avatar.tsx`

```typescript
// Shows a circular profile picture, or initials if no image is set.

import React from 'react';
import { View, Text, Image, StyleSheet } from 'react-native';

interface AvatarProps {
  name: string;         // used to generate initials fallback
  imageUrl?: string;    // optional profile photo
  size?: number;
  accentColor?: string;
}

export default function Avatar({
  name,
  imageUrl,
  size = 48,
  accentColor = '#3EE8D4',
}: AvatarProps) {
  // Get first two letters of the name for the fallback
  const initials = name
    .split(' ')
    .map((word) => word[0])
    .slice(0, 2)
    .join('')
    .toUpperCase();

  const circleStyle = {
    width: size,
    height: size,
    borderRadius: size / 2,
    backgroundColor: `${accentColor}22`,  // faint version of color
    borderWidth: 1.5,
    borderColor: `${accentColor}66`,
  };

  if (imageUrl) {
    return <Image source={{ uri: imageUrl }} style={[styles.image, circleStyle]} />;
  }

  return (
    <View style={[styles.fallback, circleStyle]}>
      <Text style={[styles.initials, { color: accentColor, fontSize: size * 0.32 }]}>
        {initials}
      </Text>
    </View>
  );
}

const styles = StyleSheet.create({
  image: {
    resizeMode: 'cover',
  },
  fallback: {
    alignItems: 'center',
    justifyContent: 'center',
  },
  initials: {
    fontWeight: '700',
    letterSpacing: 1,
  },
});
```

---

## 📄 FILE: `components/StylistCard.tsx`

```typescript
// A card showing a stylist's name, rating, price, and distance.
// Tapping it navigates to their profile.

import React from 'react';
import {
  TouchableOpacity,
  View,
  Text,
  StyleSheet,
} from 'react-native';
import { useRouter } from 'expo-router';
import Avatar from './Avatar';
import { Stylist } from '@/lib/types';
import colors from '@/constants/colors';

interface StylistCardProps {
  stylist: Stylist;
}

export default function StylistCard({ stylist }: StylistCardProps) {
  const router = useRouter();

  const handlePress = () => {
    // Navigate to the stylist's detail page.
    // The [id] in the filename becomes a dynamic route.
    router.push(`/stylist/${stylist.id}` as any);
  };

  return (
    <TouchableOpacity style={styles.card} onPress={handlePress} activeOpacity={0.85}>
      <View style={styles.row}>
        {/* Stylist photo / initials */}
        <Avatar
          name={stylist.full_name}
          imageUrl={stylist.avatar_url}
          size={52}
          accentColor={colors.purple}
        />

        <View style={styles.info}>
          {/* Name + price on the same row */}
          <View style={styles.nameRow}>
            <Text style={styles.name}>{stylist.full_name}</Text>
            <Text style={styles.price}>from ${stylist.starting_price}</Text>
          </View>

          <Text style={styles.specialty}>{stylist.specialty}</Text>

          {/* Rating + distance */}
          <View style={styles.metaRow}>
            <Text style={styles.rating}>★ {stylist.rating.toFixed(1)}</Text>
            <Text style={styles.distance}>{stylist.distance_miles} mi</Text>

            {/* Badge if stylist can come to you */}
            {stylist.is_mobile && (
              <View style={styles.mobileBadge}>
                <Text style={styles.mobileBadgeText}>🚗 Mobile</Text>
              </View>
            )}
          </View>
        </View>
      </View>
    </TouchableOpacity>
  );
}

const styles = StyleSheet.create({
  card: {
    backgroundColor: colors.card,
    borderWidth: 1,
    borderColor: colors.border,
    borderRadius: 20,
    padding: 18,
    marginBottom: 14,
  },
  row: {
    flexDirection: 'row',
    alignItems: 'center',
    gap: 14,
  },
  info: {
    flex: 1,
  },
  nameRow: {
    flexDirection: 'row',
    justifyContent: 'space-between',
    alignItems: 'center',
  },
  name: {
    fontSize: 15,
    fontWeight: '700',
    color: colors.textPrimary,
  },
  price: {
    fontSize: 14,
    fontWeight: '700',
    color: colors.teal,
  },
  specialty: {
    fontSize: 12,
    color: colors.textSecondary,
    marginTop: 2,
  },
  metaRow: {
    flexDirection: 'row',
    alignItems: 'center',
    gap: 10,
    marginTop: 8,
  },
  rating: {
    fontSize: 12,
    color: colors.gold,
    fontWeight: '600',
  },
  distance: {
    fontSize: 11,
    color: colors.textMuted,
  },
  mobileBadge: {
    backgroundColor: 'rgba(244,132,138,0.1)',
    borderWidth: 1,
    borderColor: 'rgba(244,132,138,0.3)',
    borderRadius: 100,
    paddingHorizontal: 8,
    paddingVertical: 3,
  },
  mobileBadgeText: {
    fontSize: 10,
    color: colors.rose,
    fontWeight: '700',
  },
});
```

---

## 📄 FILE: `app/_layout.tsx`

```typescript
// Root layout – the first thing Expo Router renders.
// Decides whether to show auth screens or the main app.

import { useEffect } from 'react';
import { Stack } from 'expo-router';
import { useRouter, useSegments } from 'expo-router';
import { StatusBar } from 'expo-status-bar';
import { useAuth } from '@/hooks/useAuth';

export default function RootLayout() {
  const { isLoggedIn, loading } = useAuth();
  const router = useRouter();
  const segments = useSegments();

  useEffect(() => {
    // Don't redirect while we're still checking auth status
    if (loading) return;

    // Check if user is currently in the (auth) group
    const inAuthGroup = segments[0] === '(auth)';

    if (!isLoggedIn && !inAuthGroup) {
      // Not logged in → send to login screen
      router.replace('/(auth)/login');
    } else if (isLoggedIn && inAuthGroup) {
      // Already logged in → send to home
      router.replace('/(tabs)');
    }
  }, [isLoggedIn, loading, segments]);

  return (
    <>
      {/* Dark status bar to match the dark background */}
      <StatusBar style="light" />

      {/* Stack handles screen transitions (slide, modal, etc.) */}
      <Stack screenOptions={{ headerShown: false }} />
    </>
  );
}
```

---

## 📄 FILE: `app/onboarding.tsx`

```typescript
// Shown on first launch only – introduces the app.

import React, { useRef, useState } from 'react';
import {
  View,
  Text,
  FlatList,
  StyleSheet,
  Dimensions,
  TouchableOpacity,
} from 'react-native';
import { useRouter } from 'expo-router';
import AsyncStorage from '@react-native-async-storage/async-storage';
import Button from '@/components/Button';
import colors from '@/constants/colors';

const { width } = Dimensions.get('window');

// The three onboarding slides
const SLIDES = [
  {
    key: '1',
    emoji: '✨',
    title: 'Find Your Stylist',
    subtitle: 'Browse available hair stylists near you — instantly, on demand.',
  },
  {
    key: '2',
    emoji: '📍',
    title: 'They Come To You',
    subtitle: 'Book a mobile stylist to come to your location, or go to theirs.',
  },
  {
    key: '3',
    emoji: '🔒',
    title: 'Safe & Secure',
    subtitle: 'A $25 hold is placed when you book — only charged when service starts.',
  },
];

export default function OnboardingScreen() {
  const router = useRouter();
  const flatListRef = useRef<FlatList>(null);
  const [currentIndex, setCurrentIndex] = useState(0);

  // Mark onboarding as seen and go to login
  const finishOnboarding = async () => {
    await AsyncStorage.setItem('onboarding_seen', 'true');
    router.replace('/(auth)/login');
  };

  const goNext = () => {
    if (currentIndex < SLIDES.length - 1) {
      flatListRef.current?.scrollToIndex({ index: currentIndex + 1 });
      setCurrentIndex(currentIndex + 1);
    } else {
      finishOnboarding();
    }
  };

  return (
    <View style={styles.container}>
      {/* Horizontal scrolling slides */}
      <FlatList
        ref={flatListRef}
        data={SLIDES}
        horizontal
        pagingEnabled
        scrollEnabled={false}   // we control scrolling with the button
        showsHorizontalScrollIndicator={false}
        renderItem={({ item }) => (
          <View style={styles.slide}>
            <Text style={styles.emoji}>{item.emoji}</Text>
            <Text style={styles.title}>{item.title}</Text>
            <Text style={styles.subtitle}>{item.subtitle}</Text>
          </View>
        )}
        keyExtractor={(item) => item.key}
      />

      {/* Dot indicators */}
      <View style={styles.dots}>
        {SLIDES.map((_, i) => (
          <View
            key={i}
            style={[styles.dot, i === currentIndex && styles.dotActive]}
          />
        ))}
      </View>

      {/* Navigation buttons */}
      <View style={styles.buttons}>
        <Button
          title={currentIndex === SLIDES.length - 1 ? 'Get Started' : 'Next'}
          onPress={goNext}
        />
        <TouchableOpacity onPress={finishOnboarding} style={styles.skipButton}>
          <Text style={styles.skipText}>Skip</Text>
        </TouchableOpacity>
      </View>
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: colors.background,
    paddingBottom: 40,
  },
  slide: {
    width,
    flex: 1,
    alignItems: 'center',
    justifyContent: 'center',
    paddingHorizontal: 40,
  },
  emoji: {
    fontSize: 72,
    marginBottom: 24,
  },
  title: {
    fontSize: 28,
    fontWeight: '700',
    color: colors.textPrimary,
    textAlign: 'center',
    marginBottom: 12,
  },
  subtitle: {
    fontSize: 16,
    color: colors.textSecondary,
    textAlign: 'center',
    lineHeight: 24,
  },
  dots: {
    flexDirection: 'row',
    justifyContent: 'center',
    gap: 8,
    marginBottom: 32,
  },
  dot: {
    width: 8,
    height: 8,
    borderRadius: 4,
    backgroundColor: colors.border,
  },
  dotActive: {
    backgroundColor: colors.teal,
    width: 20,   // active dot is wider
  },
  buttons: {
    paddingHorizontal: 24,
    gap: 12,
  },
  skipButton: {
    alignItems: 'center',
    paddingVertical: 8,
  },
  skipText: {
    color: colors.textMuted,
    fontSize: 14,
  },
});
```

---

## 📄 FILE: `app/(auth)/_layout.tsx`

```typescript
// Layout for all auth screens (login, signup).
// These screens share a common dark background.

import { Stack } from 'expo-router';
import { View, StyleSheet } from 'react-native';
import colors from '@/constants/colors';

export default function AuthLayout() {
  return (
    <View style={styles.container}>
      <Stack screenOptions={{ headerShown: false }} />
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: colors.background,
  },
});
```

---

## 📄 FILE: `app/(auth)/login.tsx`

```typescript
// The login screen – email + password sign in via Supabase.

import React, { useState } from 'react';
import {
  View,
  Text,
  StyleSheet,
  TouchableOpacity,
  KeyboardAvoidingView,
  Platform,
  ScrollView,
  Alert,
} from 'react-native';
import { useRouter } from 'expo-router';
import { supabase } from '@/lib/supabase';
import Input from '@/components/Input';
import Button from '@/components/Button';
import colors from '@/constants/colors';

export default function LoginScreen() {
  const router = useRouter();

  // Form state
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');
  const [loading, setLoading] = useState(false);
  const [errors, setErrors] = useState({ email: '', password: '' });

  // Simple validation before calling Supabase
  const validate = () => {
    const newErrors = { email: '', password: '' };
    let valid = true;

    if (!email.includes('@')) {
      newErrors.email = 'Please enter a valid email address';
      valid = false;
    }
    if (password.length < 6) {
      newErrors.password = 'Password must be at least 6 characters';
      valid = false;
    }

    setErrors(newErrors);
    return valid;
  };

  const handleLogin = async () => {
    if (!validate()) return;

    setLoading(true);
    const { error } = await supabase.auth.signInWithPassword({ email, password });
    setLoading(false);

    if (error) {
      // Show a friendly error message
      Alert.alert('Login failed', error.message);
    }
    // If successful, the useAuth hook in _layout.tsx automatically redirects to home
  };

  return (
    // KeyboardAvoidingView prevents the keyboard from covering the input fields
    <KeyboardAvoidingView
      style={styles.container}
      behavior={Platform.OS === 'ios' ? 'padding' : 'height'}
    >
      <ScrollView contentContainerStyle={styles.content} keyboardShouldPersistTaps="handled">
        {/* Header */}
        <Text style={styles.logo}>open chair</Text>
        <Text style={styles.tagline}>On-demand hair stylists</Text>

        {/* Form */}
        <View style={styles.form}>
          <Input
            label="Email"
            value={email}
            onChangeText={setEmail}
            keyboardType="email-address"
            autoCapitalize="none"
            autoComplete="email"
            error={errors.email}
            placeholder="you@example.com"
          />
          <Input
            label="Password"
            value={password}
            onChangeText={setPassword}
            secureTextEntry        // hides characters
            autoComplete="password"
            error={errors.password}
            placeholder="••••••••"
          />

          <Button
            title="Sign In"
            onPress={handleLogin}
            loading={loading}
            style={styles.loginButton}
          />
        </View>

        {/* Link to sign up */}
        <TouchableOpacity onPress={() => router.push('/(auth)/signup')}>
          <Text style={styles.linkText}>
            Don't have an account?{' '}
            <Text style={styles.linkHighlight}>Sign up</Text>
          </Text>
        </TouchableOpacity>
      </ScrollView>
    </KeyboardAvoidingView>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: colors.background,
  },
  content: {
    flexGrow: 1,
    justifyContent: 'center',
    paddingHorizontal: 24,
    paddingVertical: 60,
  },
  logo: {
    fontSize: 36,
    fontWeight: '700',
    color: colors.teal,
    textAlign: 'center',
    letterSpacing: 1,
    marginBottom: 8,
  },
  tagline: {
    fontSize: 14,
    color: colors.textMuted,
    textAlign: 'center',
    marginBottom: 48,
    letterSpacing: 2,
    textTransform: 'uppercase',
  },
  form: {
    marginBottom: 24,
  },
  loginButton: {
    marginTop: 8,
  },
  linkText: {
    color: colors.textSecondary,
    textAlign: 'center',
    fontSize: 14,
  },
  linkHighlight: {
    color: colors.teal,
    fontWeight: '600',
  },
});
```

---

## 📄 FILE: `app/(auth)/signup.tsx`

```typescript
// Sign up screen – create a new account with Supabase.

import React, { useState } from 'react';
import {
  View,
  Text,
  StyleSheet,
  TouchableOpacity,
  KeyboardAvoidingView,
  Platform,
  ScrollView,
  Alert,
} from 'react-native';
import { useRouter } from 'expo-router';
import { supabase } from '@/lib/supabase';
import Input from '@/components/Input';
import Button from '@/components/Button';
import colors from '@/constants/colors';
import { UserRole } from '@/lib/types';

export default function SignupScreen() {
  const router = useRouter();

  const [name, setName] = useState('');
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');
  const [role, setRole] = useState<UserRole>('client');
  const [loading, setLoading] = useState(false);

  const handleSignup = async () => {
    if (!name || !email || !password) {
      Alert.alert('Missing info', 'Please fill in all fields.');
      return;
    }

    setLoading(true);

    // Create the account in Supabase Auth
    const { data, error } = await supabase.auth.signUp({
      email,
      password,
      options: {
        // Store extra info alongside the auth account
        data: { full_name: name, role },
      },
    });

    setLoading(false);

    if (error) {
      Alert.alert('Sign up failed', error.message);
      return;
    }

    // If email confirmation is enabled in Supabase, tell the user
    if (data.session === null) {
      Alert.alert(
        'Check your email',
        'We sent you a confirmation link. Click it to activate your account.'
      );
    }
  };

  return (
    <KeyboardAvoidingView
      style={styles.container}
      behavior={Platform.OS === 'ios' ? 'padding' : 'height'}
    >
      <ScrollView contentContainerStyle={styles.content} keyboardShouldPersistTaps="handled">
        <Text style={styles.title}>Create Account</Text>
        <Text style={styles.subtitle}>Join OpenChair today</Text>

        {/* Role selector – client or stylist */}
        <View style={styles.roleRow}>
          {(['client', 'stylist'] as UserRole[]).map((r) => (
            <TouchableOpacity
              key={r}
              style={[styles.roleButton, role === r && styles.roleButtonActive]}
              onPress={() => setRole(r)}
            >
              <Text style={[styles.roleText, role === r && styles.roleTextActive]}>
                {r === 'client' ? '💅 Client' : '✂️ Stylist'}
              </Text>
            </TouchableOpacity>
          ))}
        </View>

        <Input
          label="Full Name"
          value={name}
          onChangeText={setName}
          autoCapitalize="words"
          placeholder="Jordan Davis"
        />
        <Input
          label="Email"
          value={email}
          onChangeText={setEmail}
          keyboardType="email-address"
          autoCapitalize="none"
          placeholder="you@example.com"
        />
        <Input
          label="Password"
          value={password}
          onChangeText={setPassword}
          secureTextEntry
          placeholder="At least 6 characters"
        />

        <Button title="Create Account" onPress={handleSignup} loading={loading} />

        <TouchableOpacity
          onPress={() => router.back()}
          style={styles.backButton}
        >
          <Text style={styles.linkText}>
            Already have an account?{' '}
            <Text style={styles.linkHighlight}>Sign in</Text>
          </Text>
        </TouchableOpacity>
      </ScrollView>
    </KeyboardAvoidingView>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1, backgroundColor: colors.background },
  content: {
    flexGrow: 1,
    justifyContent: 'center',
    paddingHorizontal: 24,
    paddingVertical: 60,
  },
  title: {
    fontSize: 28,
    fontWeight: '700',
    color: colors.textPrimary,
    marginBottom: 4,
  },
  subtitle: {
    fontSize: 14,
    color: colors.textSecondary,
    marginBottom: 32,
  },
  roleRow: {
    flexDirection: 'row',
    gap: 10,
    marginBottom: 24,
  },
  roleButton: {
    flex: 1,
    paddingVertical: 12,
    borderRadius: 12,
    borderWidth: 1,
    borderColor: colors.border,
    alignItems: 'center',
    backgroundColor: 'rgba(255,255,255,0.04)',
  },
  roleButtonActive: {
    borderColor: colors.teal,
    backgroundColor: colors.tealFaint,
  },
  roleText: {
    color: colors.textSecondary,
    fontWeight: '600',
    fontSize: 14,
  },
  roleTextActive: {
    color: colors.teal,
  },
  backButton: { marginTop: 20, alignItems: 'center' },
  linkText: { color: colors.textSecondary, fontSize: 14 },
  linkHighlight: { color: colors.teal, fontWeight: '600' },
});
```

---

## 📄 FILE: `app/(tabs)/_layout.tsx`

```typescript
// Defines the bottom tab bar shown when the user is logged in.

import { Tabs } from 'expo-router';
import { Ionicons } from '@expo/vector-icons';
import colors from '@/constants/colors';

export default function TabsLayout() {
  return (
    <Tabs
      screenOptions={{
        headerShown: false,
        tabBarStyle: {
          backgroundColor: 'rgba(8, 8, 20, 0.9)',
          borderTopColor: colors.border,
          paddingBottom: 8,
          height: 72,
        },
        tabBarActiveTintColor: colors.teal,
        tabBarInactiveTintColor: colors.textMuted,
        tabBarLabelStyle: {
          fontSize: 10,
          fontWeight: '600',
        },
      }}
    >
      <Tabs.Screen
        name="index"
        options={{
          title: 'Home',
          tabBarIcon: ({ color, size }) => (
            <Ionicons name="home-outline" color={color} size={size} />
          ),
        }}
      />
      <Tabs.Screen
        name="bookings"
        options={{
          title: 'Bookings',
          tabBarIcon: ({ color, size }) => (
            <Ionicons name="calendar-outline" color={color} size={size} />
          ),
        }}
      />
      <Tabs.Screen
        name="profile"
        options={{
          title: 'Profile',
          tabBarIcon: ({ color, size }) => (
            <Ionicons name="person-outline" color={color} size={size} />
          ),
        }}
      />
    </Tabs>
  );
}
```

---

## 📄 FILE: `app/(tabs)/index.tsx`

```typescript
// Home screen – shows a list of available stylists nearby.
// This is the main "browse" feature of the app.

import React, { useEffect, useState } from 'react';
import {
  View,
  Text,
  FlatList,
  StyleSheet,
  SafeAreaView,
  ActivityIndicator,
  RefreshControl,
} from 'react-native';
import { supabase } from '@/lib/supabase';
import { Stylist } from '@/lib/types';
import StylistCard from '@/components/StylistCard';
import colors from '@/constants/colors';

export default function HomeScreen() {
  const [stylists, setStylists] = useState<Stylist[]>([]);
  const [loading, setLoading] = useState(true);
  const [refreshing, setRefreshing] = useState(false);
  const [error, setError] = useState('');

  // Fetch stylists when the screen loads
  useEffect(() => {
    fetchStylists();
  }, []);

  const fetchStylists = async () => {
    setError('');

    // Query Supabase for active stylists
    const { data, error } = await supabase
      .from('stylists')
      .select('*')
      .eq('is_active', true)     // only show active stylists
      .order('rating', { ascending: false });  // best rated first

    if (error) {
      setError('Could not load stylists. Pull down to retry.');
    } else {
      setStylists(data ?? []);
    }

    setLoading(false);
    setRefreshing(false);
  };

  // Pull-to-refresh handler
  const handleRefresh = () => {
    setRefreshing(true);
    fetchStylists();
  };

  if (loading) {
    return (
      <SafeAreaView style={styles.centered}>
        <ActivityIndicator color={colors.teal} size="large" />
      </SafeAreaView>
    );
  }

  return (
    <SafeAreaView style={styles.container}>
      {/* Header */}
      <View style={styles.header}>
        <Text style={styles.title}>OpenChair</Text>
        <Text style={styles.location}>📍 South Fulton, GA</Text>
      </View>

      {/* Error message */}
      {error ? (
        <Text style={styles.errorText}>{error}</Text>
      ) : null}

      {/* List of stylists */}
      <FlatList
        data={stylists}
        keyExtractor={(item) => item.id}
        renderItem={({ item }) => <StylistCard stylist={item} />}
        contentContainerStyle={styles.listContent}
        // Pull-to-refresh
        refreshControl={
          <RefreshControl
            refreshing={refreshing}
            onRefresh={handleRefresh}
            tintColor={colors.teal}
          />
        }
        // Empty state
        ListEmptyComponent={
          <Text style={styles.emptyText}>
            No stylists available right now. Check back soon!
          </Text>
        }
      />
    </SafeAreaView>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: colors.background,
  },
  centered: {
    flex: 1,
    backgroundColor: colors.background,
    alignItems: 'center',
    justifyContent: 'center',
  },
  header: {
    paddingHorizontal: 24,
    paddingTop: 16,
    paddingBottom: 8,
  },
  title: {
    fontSize: 28,
    fontWeight: '700',
    color: colors.teal,
    letterSpacing: 1,
  },
  location: {
    fontSize: 12,
    color: colors.textMuted,
    marginTop: 4,
  },
  listContent: {
    padding: 24,
    paddingTop: 8,
  },
  emptyText: {
    color: colors.textMuted,
    textAlign: 'center',
    marginTop: 60,
    fontSize: 14,
    lineHeight: 22,
  },
  errorText: {
    color: colors.rose,
    textAlign: 'center',
    padding: 16,
    fontSize: 13,
  },
});
```

---

## 📄 FILE: `app/(tabs)/bookings.tsx`

```typescript
// Shows the logged-in user's past and upcoming bookings.

import React, { useEffect, useState } from 'react';
import {
  View,
  Text,
  FlatList,
  StyleSheet,
  SafeAreaView,
  ActivityIndicator,
} from 'react-native';
import { supabase } from '@/lib/supabase';
import { useAuth } from '@/hooks/useAuth';
import { Booking } from '@/lib/types';
import colors from '@/constants/colors';

// Status badge colors
const STATUS_COLORS: Record<string, string> = {
  pending: colors.gold,
  accepted: colors.teal,
  confirmed: colors.teal,
  completed: colors.sage,
  cancelled: colors.rose,
};

export default function BookingsScreen() {
  const { user } = useAuth();
  const [bookings, setBookings] = useState<Booking[]>([]);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    if (user) fetchBookings();
  }, [user]);

  const fetchBookings = async () => {
    const { data, error } = await supabase
      .from('bookings')
      .select('*')
      .eq('client_id', user!.id)          // only this user's bookings
      .order('created_at', { ascending: false });  // newest first

    if (!error) setBookings(data ?? []);
    setLoading(false);
  };

  if (loading) {
    return (
      <SafeAreaView style={styles.centered}>
        <ActivityIndicator color={colors.teal} />
      </SafeAreaView>
    );
  }

  return (
    <SafeAreaView style={styles.container}>
      <Text style={styles.title}>My Bookings</Text>

      <FlatList
        data={bookings}
        keyExtractor={(item) => item.id}
        contentContainerStyle={styles.list}
        renderItem={({ item }) => (
          <View style={styles.card}>
            {/* Service name + status badge */}
            <View style={styles.cardHeader}>
              <Text style={styles.serviceName}>{item.service_name}</Text>
              <View style={[styles.badge, { backgroundColor: `${STATUS_COLORS[item.status]}22` }]}>
                <Text style={[styles.badgeText, { color: STATUS_COLORS[item.status] }]}>
                  {item.status.charAt(0).toUpperCase() + item.status.slice(1)}
                </Text>
              </View>
            </View>

            {/* Mode indicator */}
            <Text style={styles.mode}>
              {item.mode === 'come-to-me' ? '🚗 Stylist coming to you' : '📍 Going to stylist'}
            </Text>

            {/* Date */}
            <Text style={styles.date}>
              {new Date(item.created_at).toLocaleDateString('en-US', {
                month: 'long',
                day: 'numeric',
                year: 'numeric',
              })}
            </Text>
          </View>
        )}
        ListEmptyComponent={
          <Text style={styles.emptyText}>
            You haven't made any bookings yet.{'\n'}Browse stylists to get started!
          </Text>
        }
      />
    </SafeAreaView>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1, backgroundColor: colors.background },
  centered: { flex: 1, backgroundColor: colors.background, alignItems: 'center', justifyContent: 'center' },
  title: {
    fontSize: 24,
    fontWeight: '700',
    color: colors.textPrimary,
    paddingHorizontal: 24,
    paddingTop: 20,
    paddingBottom: 8,
  },
  list: { padding: 24 },
  card: {
    backgroundColor: colors.card,
    borderWidth: 1,
    borderColor: colors.border,
    borderRadius: 16,
    padding: 16,
    marginBottom: 12,
  },
  cardHeader: {
    flexDirection: 'row',
    justifyContent: 'space-between',
    alignItems: 'center',
    marginBottom: 8,
  },
  serviceName: {
    fontSize: 15,
    fontWeight: '700',
    color: colors.textPrimary,
  },
  badge: {
    paddingHorizontal: 10,
    paddingVertical: 4,
    borderRadius: 100,
  },
  badgeText: {
    fontSize: 11,
    fontWeight: '700',
  },
  mode: {
    fontSize: 12,
    color: colors.textSecondary,
    marginBottom: 4,
  },
  date: {
    fontSize: 11,
    color: colors.textMuted,
  },
  emptyText: {
    color: colors.textMuted,
    textAlign: 'center',
    marginTop: 60,
    fontSize: 14,
    lineHeight: 22,
  },
});
```

---

## 📄 FILE: `app/(tabs)/profile.tsx`

```typescript
// Shows the logged-in user's profile and a sign-out button.

import React from 'react';
import { View, Text, StyleSheet, SafeAreaView, Alert } from 'react-native';
import { supabase } from '@/lib/supabase';
import { useAuth } from '@/hooks/useAuth';
import Avatar from '@/components/Avatar';
import Button from '@/components/Button';
import colors from '@/constants/colors';

export default function ProfileScreen() {
  const { user } = useAuth();

  // The user's display name comes from the metadata we stored at signup
  const displayName = user?.user_metadata?.full_name ?? 'User';
  const role = user?.user_metadata?.role ?? 'client';

  const handleSignOut = async () => {
    Alert.alert('Sign Out', 'Are you sure you want to sign out?', [
      { text: 'Cancel', style: 'cancel' },
      {
        text: 'Sign Out',
        style: 'destructive',
        onPress: async () => {
          await supabase.auth.signOut();
          // The _layout.tsx auth listener will automatically redirect to login
        },
      },
    ]);
  };

  return (
    <SafeAreaView style={styles.container}>
      {/* Profile header */}
      <View style={styles.header}>
        <Avatar name={displayName} size={80} accentColor={colors.teal} />
        <Text style={styles.name}>{displayName}</Text>
        <Text style={styles.email}>{user?.email}</Text>

        {/* Role badge */}
        <View style={styles.roleBadge}>
          <Text style={styles.roleText}>
            {role === 'stylist' ? '✂️ Stylist' : '💅 Client'}
          </Text>
        </View>
      </View>

      {/* Stats row */}
      <View style={styles.stats}>
        {[
          { label: 'Bookings', value: '0' },
          { label: 'Rating', value: '—' },
          { label: 'Joined', value: new Date(user?.created_at ?? '').getFullYear().toString() },
        ].map((stat) => (
          <View key={stat.label} style={styles.stat}>
            <Text style={styles.statValue}>{stat.value}</Text>
            <Text style={styles.statLabel}>{stat.label}</Text>
          </View>
        ))}
      </View>

      {/* Sign out */}
      <View style={styles.actions}>
        <Button
          title="Sign Out"
          variant="danger"
          onPress={handleSignOut}
        />
      </View>
    </SafeAreaView>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1, backgroundColor: colors.background },
  header: {
    alignItems: 'center',
    paddingTop: 32,
    paddingBottom: 24,
    paddingHorizontal: 24,
    borderBottomWidth: 1,
    borderBottomColor: colors.border,
  },
  name: {
    fontSize: 22,
    fontWeight: '700',
    color: colors.textPrimary,
    marginTop: 14,
  },
  email: {
    fontSize: 13,
    color: colors.textMuted,
    marginTop: 4,
  },
  roleBadge: {
    marginTop: 10,
    backgroundColor: colors.tealFaint,
    borderWidth: 1,
    borderColor: `${colors.teal}44`,
    paddingHorizontal: 14,
    paddingVertical: 5,
    borderRadius: 100,
  },
  roleText: {
    color: colors.teal,
    fontSize: 12,
    fontWeight: '700',
  },
  stats: {
    flexDirection: 'row',
    paddingVertical: 24,
    paddingHorizontal: 24,
    borderBottomWidth: 1,
    borderBottomColor: colors.border,
  },
  stat: {
    flex: 1,
    alignItems: 'center',
  },
  statValue: {
    fontSize: 22,
    fontWeight: '700',
    color: colors.teal,
  },
  statLabel: {
    fontSize: 11,
    color: colors.textMuted,
    marginTop: 4,
  },
  actions: {
    padding: 24,
    marginTop: 'auto',  // push to the bottom
  },
});
```

---

## 📄 FILE: `app.json`

```json
{
  "expo": {
    "name": "OpenChair",
    "slug": "openchair",
    "version": "1.0.0",
    "orientation": "portrait",
    "icon": "./assets/icon.png",
    "userInterfaceStyle": "dark",
    "splash": {
      "image": "./assets/splash.png",
      "resizeMode": "contain",
      "backgroundColor": "#0A0A1A"
    },
    "ios": {
      "supportsTablet": false,
      "bundleIdentifier": "com.yourname.openchair"
    },
    "android": {
      "adaptiveIcon": {
        "foregroundImage": "./assets/adaptive-icon.png",
        "backgroundColor": "#0A0A1A"
      },
      "package": "com.yourname.openchair"
    },
    "plugins": ["expo-router"],
    "scheme": "openchair",
    "extra": {
      "eas": {
        "projectId": "YOUR_EAS_PROJECT_ID"
      }
    }
  }
}
```

---

## 📄 FILE: `package.json`

```json
{
  "name": "openchair",
  "main": "expo-router/entry",
  "version": "1.0.0",
  "scripts": {
    "start": "expo start",
    "android": "expo start --android",
    "ios": "expo start --ios"
  },
  "dependencies": {
    "@expo/vector-icons": "^14.0.0",
    "@react-native-async-storage/async-storage": "1.23.1",
    "@supabase/supabase-js": "^2.43.0",
    "expo": "~51.0.0",
    "expo-router": "~3.5.0",
    "expo-status-bar": "~1.12.1",
    "react": "18.2.0",
    "react-native": "0.74.1",
    "react-native-url-polyfill": "^2.0.0"
  },
  "devDependencies": {
    "@babel/core": "^7.24.0",
    "@types/react": "~18.2.0",
    "typescript": "^5.0.0"
  }
}
```

---

## 📄 FILE: `tsconfig.json`

```json
{
  "extends": "expo/tsconfig.base",
  "compilerOptions": {
    "strict": true,
    "baseUrl": ".",
    "paths": {
      "@/*": ["./*"]
    }
  }
}
```

---

## 📄 FILE: `README.md`

```markdown
# OpenChair – On-Demand Hair Stylists 💇

A mobile app connecting clients with nearby hair stylists, built with
Expo React Native and Supabase.

---

## What You Need Before Starting

Install these on your computer (click the links):

1. **Node.js** → https://nodejs.org (download the "LTS" version)
2. **Expo Go app** on your phone → App Store or Google Play
3. A free **Supabase account** → https://supabase.com

---

## Step 1: Install the App on Your Computer

Open Terminal (Mac) or Command Prompt (Windows) and run these commands
one by one. Press Enter after each one.

```bash
# 1. Download the project code
git clone https://github.com/YOUR_USERNAME/openchair.git

# 2. Go into the project folder
cd openchair

# 3. Install all the libraries the app needs
npm install

# 4. Install the Expo command-line tool globally
npm install -g expo-cli eas-cli
```

---

## Step 2: Set Up Your Environment File

```bash
# Copy the example file to create your real .env file
cp .env.example .env
```

Then open the `.env` file in any text editor and fill in your
Supabase values (see Step 3 below for where to get them).

---

## Step 3: Set Up Supabase

### 3a. Create a Project
1. Go to https://supabase.com and sign up for free
2. Click **New Project**
3. Name it "openchair", choose a password, pick a region near you
4. Wait ~2 minutes for it to set up

### 3b. Get Your API Keys
1. In your Supabase project, click **Settings** (gear icon) → **API**
2. Copy the **Project URL** → paste into `.env` as `EXPO_PUBLIC_SUPABASE_URL`
3. Copy the **anon public** key → paste into `.env` as `EXPO_PUBLIC_SUPABASE_ANON_KEY`

### 3c. Create the Database Tables
1. In Supabase, click **SQL Editor** in the left sidebar
2. Click **New Query**
3. Paste the SQL below and click **Run**

```sql
-- Stylists table
create table stylists (
  id uuid primary key default gen_random_uuid(),
  user_id uuid references auth.users(id),
  full_name text not null,
  specialty text,
  bio text,
  rating numeric default 5.0,
  review_count int default 0,
  distance_miles numeric default 0.5,
  starting_price int default 45,
  is_active boolean default false,
  is_mobile boolean default false,
  travel_fee int default 0,
  avatar_url text,
  created_at timestamptz default now()
);

-- Bookings table
create table bookings (
  id uuid primary key default gen_random_uuid(),
  client_id uuid references auth.users(id),
  stylist_id uuid references stylists(id),
  service_id uuid,
  service_name text not null,
  status text default 'pending',
  mode text default 'come-to-stylist',
  client_address text,
  booking_fee_paid boolean default false,
  created_at timestamptz default now()
);

-- Allow users to read stylists
create policy "Anyone can view stylists"
  on stylists for select
  using (true);

-- Enable Row Level Security
alter table stylists enable row level security;
alter table bookings enable row level security;

-- Allow users to view their own bookings
create policy "Users see own bookings"
  on bookings for select
  using (auth.uid() = client_id);

-- Insert some sample stylists to see in the app
insert into stylists (full_name, specialty, bio, rating, review_count, distance_miles, starting_price, is_active, is_mobile, travel_fee)
values
  ('Aaliyah Brooks', 'Natural Hair & Braids', 'Expert in protective styles.', 4.9, 128, 0.4, 50, true, true, 15),
  ('Marcus Reid', 'Cuts & Fades', 'Precision cuts for all hair types.', 4.8, 94, 0.8, 35, true, false, 0),
  ('Jasmine Cole', 'Color & Extensions', 'Balayage, highlights, and installs.', 4.7, 76, 1.2, 85, true, true, 20);
```

---

## Step 4: Run the App on Your Phone

```bash
# Start the development server
npm start
```

Your terminal will show a QR code.

1. Open the **Expo Go** app on your phone
2. Tap **Scan QR Code**
3. Point your camera at the QR code
4. The app will load on your phone! 🎉

> **Note:** Your phone and computer must be on the same Wi-Fi network.

---

## Step 5: Build for the App Store (EAS Build)

EAS (Expo Application Services) lets you create real app files
you can submit to the App Store or Google Play.

```bash
# Log in to your Expo account (create one free at expo.dev)
eas login

# Set up EAS for this project (run once)
eas build:configure

# Build for iPhone (takes ~15 minutes, happens in the cloud)
eas build --platform ios

# Build for Android
eas build --platform android

# Build for both at the same time
eas build --platform all
```

After the build finishes:
- **iOS**: Download the `.ipa` file and submit via Transporter app
- **Android**: Download the `.apk` or `.aab` and upload to Google Play Console

---

## Common Errors & Fixes

### ❌ "Cannot connect to Metro bundler"
**Fix:** Make sure your phone and computer are on the **same Wi-Fi network**.
If using a hotspot, try switching to regular Wi-Fi.

---

### ❌ "Module not found: @supabase/supabase-js"
**Fix:** You forgot to install packages. Run:
```bash
npm install
```

---

### ❌ Blank white screen or "Network request failed"
**Fix:** Your `.env` file is missing or has wrong values.
Double-check that `EXPO_PUBLIC_SUPABASE_URL` and `EXPO_PUBLIC_SUPABASE_ANON_KEY`
are correct (no extra spaces).

---

### ❌ "Invalid API key" from Supabase
**Fix:** You may have used the **service_role** key instead of the **anon** key.
The anon key is safe for apps. The service_role key is secret — never put it in your app.

---

### ❌ No stylists showing up on Home screen
**Fix:** Run the SQL insert statements in Step 3c to add sample data.
Also check that `is_active = true` on your stylists rows.

---

### ❌ App crashes on startup
**Fix:** Check that your `app.json` has a valid `scheme` field.
Also make sure `expo-router` is installed:
```bash
npx expo install expo-router
```

---

### ❌ TypeScript errors with red underlines
**Fix:** TypeScript errors don't stop the app from running — they're just warnings.
If the app runs on your phone, you're fine. Fix them over time as you learn.

---

## Project Structure Quick Reference

| Folder/File | What it does |
|---|---|
| `app/` | Every file here becomes a screen |
| `app/_layout.tsx` | Root — controls auth routing |
| `app/(auth)/` | Login & signup screens |
| `app/(tabs)/` | Main app screens with bottom tabs |
| `components/` | Reusable UI pieces |
| `lib/supabase.ts` | Connects to your database |
| `lib/types.ts` | Describes the shape of your data |
| `hooks/useAuth.ts` | Tells you if the user is logged in |
| `constants/colors.ts` | All the app's colors in one place |
| `.env` | Your secret keys (never share this file) |

---

## Next Steps

Once the app is running, here's what to build next:

1. **Stylist detail screen** – `app/stylist/[id].tsx` with services list
2. **Booking request flow** – let clients request a booking
3. **Supabase Realtime** – live updates when booking status changes
4. **Push notifications** – alert stylists of new requests
5. **Stripe payments** – add real payment processing

---

*Built with Expo + React Native + Supabase*
```
```

---

> **To run this project:**
> 1. Copy all files above into their correct paths
> 2. Run `npm install`
> 3. Copy `.env.example` to `.env` and fill in your Supabase keys
> 4. Run `npm start` and scan the QR code with Expo Go on your phone
