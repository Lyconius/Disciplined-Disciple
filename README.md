const ComponentFunction = function() {
  // @section:imports @depends:[]
  const React = require('react');
  const { useState, useEffect, useContext, useMemo, useCallback } = React;
  const { View, Text, StyleSheet, ScrollView, TouchableOpacity, TextInput, Modal, Alert, Platform, StatusBar, ActivityIndicator, KeyboardAvoidingView, Dimensions } = require('react-native');
  const { Ionicons } = require('@react-native-vector-icons/ionicons');
  const { MaterialIcons } = require('@react-native-vector-icons/material-icons');
  const { createBottomTabNavigator } = require('@react-navigation/bottom-tabs');
  const { useSafeAreaInsets } = require('react-native-safe-area-context');
  const { useQuery, useMutation, useStorage } = require('platform-hooks');
  const { useShare } = require('platform-hooks');
  const { useAudio } = require('platform-hooks');
  // @end:imports

  // @section:theme @depends:[]
  var PRIMARY = '#2C5282';
  var PRIMARY_LIGHT = '#3A6BA8';
  var PRIMARY_DARK = '#1A365D';
  var ACCENT = '#D69E2E';
  var ACCENT_LIGHT = '#F6E05E';
  var BACKGROUND = '#EBF4FF';
  var CARD = '#FFFFFF';
  var TEXT_PRIMARY = '#1A202C';
  var TEXT_SECONDARY = '#4A5568';
  var TEXT_MUTED = '#718096';
  var SUCCESS = '#38A169';
  var BORDER = '#BEE3F8';
  var GOLD = '#D69E2E';
  var TAB_MENU_HEIGHT = Platform.OS === 'web' ? 56 : 49;
  var SCROLL_EXTRA_PADDING = 16;
  var WEB_TAB_MENU_PADDING = 90;
  var FAB_SPACING = 16;
  var HEADER_HEIGHT = 56;
  // @end:theme

  // @section:navigation-setup @depends:[]
  var Tab = createBottomTabNavigator();
  // @end:navigation-setup

  // @section:ThemeContext @depends:[theme]
  var ThemeContext = React.createContext({ theme: {}, darkMode: false, toggleDarkMode: function() {} });
  var ThemeProvider = function(props) {
    var darkModeState = useState(false);
    var darkMode = darkModeState[0];
    var setDarkMode = darkModeState[1];
    var toggleDarkMode = useCallback(function() { setDarkMode(function(p) { return !p; }); }, []);
    var theme = useMemo(function() {
      return {
        primary: darkMode ? PRIMARY_LIGHT : PRIMARY,
        primaryDark: darkMode ? PRIMARY : PRIMARY_DARK,
        accent: ACCENT,
        accentLight: ACCENT_LIGHT,
        background: darkMode ? '#1A202C' : BACKGROUND,
        card: darkMode ? '#2D3748' : CARD,
        textPrimary: darkMode ? '#F7FAFC' : TEXT_PRIMARY,
        textSecondary: darkMode ? '#CBD5E0' : TEXT_SECONDARY,
        textMuted: darkMode ? '#A0AEC0' : TEXT_MUTED,
        success: SUCCESS,
        border: darkMode ? '#4A5568' : BORDER,
        gold: GOLD,
        checkBg: darkMode ? '#2D3748' : '#F0F7FF',
        checkedBg: darkMode ? '#2C5282' : '#DBEAFE',
      };
    }, [darkMode]);
    var value = useMemo(function() {
      return { theme: theme, darkMode: darkMode, toggleDarkMode: toggleDarkMode };
    }, [theme, darkMode, toggleDarkMode]);
    return React.createElement(ThemeContext.Provider, { value: value }, props.children);
  };
  var useTheme = function() { return useContext(ThemeContext); };
  // @end:ThemeContext

  // @section:static-data @depends:[]
  var WEEKLY_VERSES = [
    { week: 1, ref: 'Hebrews 12:2', text: 'Let us fix our eyes on Jesus, the author and perfecter of our faith.', theme: 'Focus on Christ', prompt: 'How can you fix your eyes on Jesus in the distractions of today?' },
    { week: 2, ref: 'Colossians 3:17', text: 'And whatever you do, whether in word or deed, do it all in the name of the Lord Jesus.', theme: 'Living for His Glory', prompt: 'What area of your life most needs to be surrendered to Christ today?' },
    { week: 3, ref: 'Romans 12:2', text: 'Do not conform to the pattern of this world, but be transformed by the renewing of your mind.', theme: 'Transformed Mind', prompt: 'What worldly pattern are you most tempted to conform to?' },
    { week: 4, ref: 'Philippians 4:13', text: 'I can do all this through him who gives me strength.', theme: 'Strength in Christ', prompt: 'What challenge requires you to depend fully on Christ\'s strength today?' },
    { week: 5, ref: 'Matthew 6:33', text: 'But seek first his kingdom and his righteousness, and all these things will be given to you as well.', theme: 'First Things First', prompt: 'What are you prioritizing above the Kingdom of God right now?' },
    { week: 6, ref: 'John 15:5', text: 'I am the vine; you are the branches. If you remain in me and I in you, you will bear much fruit.', theme: 'Abiding in Christ', prompt: 'What spiritual practices help you remain connected to Jesus as the vine?' },
    { week: 7, ref: 'Psalm 119:11', text: 'I have hidden your word in my heart that I might not sin against you.', theme: 'Word in the Heart', prompt: 'How has memorizing Scripture protected you from temptation recently?' },
    { week: 8, ref: '2 Timothy 1:7', text: 'For the Spirit God gave us does not make us timid, but gives us power, love and self-discipline.', theme: 'Spirit of Power', prompt: 'Where in your life do you most need the Spirit\'s power and self-discipline?' },
    { week: 9, ref: 'Galatians 2:20', text: 'I have been crucified with Christ and I no longer live, but Christ lives in me.', theme: 'Crucified with Christ', prompt: 'What part of self still needs to be crucified so Christ can live fully through you?' },
    { week: 10, ref: 'Isaiah 40:31', text: 'Those who hope in the LORD will renew their strength. They will soar on wings like eagles.', theme: 'Renewed Strength', prompt: 'Are you waiting on the Lord or trying to manufacture strength on your own?' },
    { week: 11, ref: 'Proverbs 3:5-6', text: 'Trust in the LORD with all your heart and lean not on your own understanding.', theme: 'Trusting Completely', prompt: 'Which decision are you struggling to trust God with right now?' },
    { week: 12, ref: 'Jeremiah 29:13', text: 'You will seek me and find me when you seek me with all your heart.', theme: 'Wholehearted Seeking', prompt: 'What does it mean to seek God with your whole heart, not just part of it?' },
  ];

  var CHRISTLIKE_TRAITS = [
    'Gentleness', 'Humility', 'Patience', 'Compassion', 'Courage',
    'Generosity', 'Honesty', 'Purity', 'Faithfulness', 'Self-Control',
    'Forgiveness', 'Joy', 'Peace', 'Kindness', 'Wisdom'
  ];

  var getWeekNumber = function() {
    var d = new Date();
    var date = new Date(Date.UTC(d.getFullYear(), d.getMonth(), d.getDate()));
    var dayNum = date.getUTCDay() || 7;
    date.setUTCDate(date.getUTCDate() + 4 - dayNum);
    var yearStart = new Date(Date.UTC(date.getUTCFullYear(), 0, 1));
    return Math.ceil((((date - yearStart) / 86400000) + 1) / 7);
  };

  var getTodayString = function() {
    var d = new Date();
    return d.getFullYear() + '-' + String(d.getMonth() + 1).padStart ? (d.getFullYear() + '-' + (d.getMonth() + 1 < 10 ? '0' : '') + (d.getMonth() + 1) + '-' + (d.getDate() < 10 ? '0' : '') + d.getDate()) : '';
  };

  var getMonthYear = function() {
    var d = new Date();
    var months = ['January','February','March','April','May','June','July','August','September','October','November','December'];
    return months[d.getMonth()] + ' ' + d.getFullYear();
  };

  var getCurrentWeekVerse = function() {
    var wk = getWeekNumber();
    var idx = (wk - 1) % WEEKLY_VERSES.length;
    return WEEKLY_VERSES[idx];
  };

  var DEFAULT_MORNING = {
    date: '',
    dayOffered: false,
    scriptureRead: false,
    questionGod: false,
    questionPeople: false,
    questionObey: false,
    questionShare: false,
    verseReview: false,
    actsAdoration: false,
    actsConfession: false,
    actsThanksgiving: false,
    actsSupplication: false,
    traitChosen: '',
    morningNotes: '',
    completed: false,
  };

  var DEFAULT_DAYTIME = {
    date: '',
    pausePrayer: false,
    mealPrayer: false,
    difficultConv: false,
    kindness: false,
    encouragement: false,
    shareFaith: false,
    practiceVerse: false,
    thanksgiving: false,
    daytimeNotes: '',
  };

  var DEFAULT_EVENING = {
    date: '',
    psalmRead: false,
    journalGodSaw: false,
    journalObeyed: false,
    journalFailed: false,
    journalConfess: false,
    journalLoved: false,
    journalTeaching: false,
    bedPrayer: false,
    gratitude: false,
    eveningJournal: '',
    completed: false,
  };

  var DEFAULT_WEEKLY = {
    weekNumber: 0,
    worship: false,
    aloneTime: false,
    fast: false,
    encourage: false,
    shareFaith: false,
    verseReview: false,
  };

  var DEFAULT_MONTHLY = {
    monthYear: '',
    growthArea: '',
    scripture: '',
    reference: '',
    notes: '',
  };
  // @end:static-data

  // @section:shared-state @depends:[static-data]
  var SharedStateContext = React.createContext({});
  var SharedStateProvider = function(props) {
    var morningResult = useStorage('morning_discipline_v2', DEFAULT_MORNING);
    var morningState = morningResult[0];
    var setMorningState = morningResult[1];

    var daytimeResult = useStorage('daytime_discipline_v2', DEFAULT_DAYTIME);
    var daytimeState = daytimeResult[0];
    var setDaytimeState = daytimeResult[1];

    var eveningResult = useStorage('evening_discipline_v2', DEFAULT_EVENING);
    var eveningState = eveningResult[0];
    var setEveningState = eveningResult[1];

    var weeklyResult = useStorage('weekly_discipline_v2', DEFAULT_WEEKLY);
    var weeklyState = weeklyResult[0];
    var setWeeklyState = weeklyResult[1];

    var monthlyResult = useStorage('monthly_focus_v2', DEFAULT_MONTHLY);
    var monthlyState = monthlyResult[0];
    var setMonthlyState = monthlyResult[1];

    var today = getTodayString();
    var weekNum = getWeekNumber();

    useEffect(function() {
      if (morningState && morningState.date !== today) {
        setMorningState(Object.assign({}, DEFAULT_MORNING, { date: today }));
      }
    }, [today]);

    useEffect(function() {
      if (daytimeState && daytimeState.date !== today) {
        setDaytimeState(Object.assign({}, DEFAULT_DAYTIME, { date: today }));
      }
    }, [today]);

    useEffect(function() {
      if (eveningState && eveningState.date !== today) {
        setEveningState(Object.assign({}, DEFAULT_EVENING, { date: today }));
      }
    }, [today]);

    useEffect(function() {
      if (weeklyState && weeklyState.weekNumber !== weekNum) {
        setWeeklyState(Object.assign({}, DEFAULT_WEEKLY, { weekNumber: weekNum }));
      }
    }, [weekNum]);

    useEffect(function() {
      if (monthlyState && monthlyState.monthYear === '') {
        setMonthlyState(Object.assign({}, DEFAULT_MONTHLY, { monthYear: getMonthYear() }));
      }
    }, []);

    var calcMorningProgress = function(ms) {
      if (!ms) return 0;
      var fields = ['dayOffered','scriptureRead','questionGod','questionPeople','questionObey','questionShare','verseReview','actsAdoration','actsConfession','actsThanksgiving','actsSupplication'];
      var done = fields.filter(function(f) { return ms[f]; }).length;
      var hasT = ms.traitChosen && ms.traitChosen.length > 0 ? 1 : 0;
      return done + hasT;
    };

    var calcDaytimeProgress = function(ds) {
      if (!ds) return 0;
      var fields = ['pausePrayer','mealPrayer','difficultConv','kindness','encouragement','shareFaith','practiceVerse','thanksgiving'];
      return fields.filter(function(f) { return ds[f]; }).length;
    };

    var calcEveningProgress = function(es) {
      if (!es) return 0;
      var fields = ['psalmRead','journalGodSaw','journalObeyed','journalFailed','journalConfess','journalLoved','journalTeaching','bedPrayer','gratitude'];
      return fields.filter(function(f) { return es[f]; }).length;
    };

    var morningProgress = calcMorningProgress(morningState);
    var morningTotal = 12;
    var daytimeProgress = calcDaytimeProgress(daytimeState);
    var daytimeTotal = 8;
    var eveningProgress = calcEveningProgress(eveningState);
    var eveningTotal = 9;

    var value = useMemo(function() {
      return {
        morningState: morningState, setMorningState: setMorningState,
        daytimeState: daytimeState, setDaytimeState: setDaytimeState,
        eveningState: eveningState, setEveningState: setEveningState,
        weeklyState: weeklyState, setWeeklyState: setWeeklyState,
        monthlyState: monthlyState, setMonthlyState: setMonthlyState,
        morningProgress: morningProgress, morningTotal: morningTotal,
        daytimeProgress: daytimeProgress, daytimeTotal: daytimeTotal,
        eveningProgress: eveningProgress, eveningTotal: eveningTotal,
        today: today, weekNum: weekNum,
      };
    }, [morningState, daytimeState, eveningState, weeklyState, monthlyState, morningProgress, daytimeProgress, eveningProgress, today, weekNum]);

    return React.createElement(SharedStateContext.Provider, { value: value }, props.children);
  };
  var useShared = function() { return useContext(SharedStateContext); };
  // @end:shared-state

  // @section:audio-setup @depends:[imports]
  var AudioContext = React.createContext({ isPlaying: false, handlePlayPause: function() {} });
  var AudioProvider = function(props) {
    var audioHook = useAudio();
    var nativePlay = audioHook.play;
    var nativePause = audioHook.pause;
    var nativeIsPlaying = audioHook.isPlaying;
    var webAudioRef = React.useRef(null);
    var webIsPlayingState = useState(false);
    var webIsPlaying = webIsPlayingState[0];
    var setWebIsPlaying = webIsPlayingState[1];
    var AMBIENT_URL = '';
    var handlePlayPause = useCallback(function() {
      if (!AMBIENT_URL) return;
      if (Platform.OS === 'web') {
        if (!webAudioRef.current) {
          webAudioRef.current = new Audio(AMBIENT_URL);
          webAudioRef.current.onended = function() { setWebIsPlaying(false); };
          webAudioRef.current.loop = true;
        }
        if (webIsPlaying) { webAudioRef.current.pause(); setWebIsPlaying(false); }
        else { webAudioRef.current.play(); setWebIsPlaying(true); }
      } else {
        nativeIsPlaying ? nativePause() : nativePlay(AMBIENT_URL);
      }
    }, [webIsPlaying, nativeIsPlaying, nativePlay, nativePause]);
    var isCurrentlyPlaying = Platform.OS === 'web' ? webIsPlaying : nativeIsPlaying;
    useEffect(function() {
      return function() {
        if (webAudioRef.current) { webAudioRef.current.pause(); webAudioRef.current = null; }
      };
    }, []);
    var val = useMemo(function() {
      return { isPlaying: isCurrentlyPlaying, handlePlayPause: handlePlayPause, hasAudio: !!AMBIENT_URL };
    }, [isCurrentlyPlaying, handlePlayPause]);
    return React.createElement(AudioContext.Provider, { value: val }, props.children);
  };
  var useAudioCtx = function() { return useContext(AudioContext); };
  // @end:audio-setup

  // @section:CheckItem @depends:[theme]
  var CheckItem = function(props) {
    var checked = props.checked;
    var onToggle = props.onToggle;
    var label = props.label;
    var subLabel = props.subLabel;
    var indent = props.indent || false;
    var theme = props.theme;
    var id = props.id || 'check-item';
    return React.createElement(TouchableOpacity, {
      onPress: onToggle,
      style: {
        flexDirection: 'row',
        alignItems: 'flex-start',
        paddingVertical: 10,
        paddingHorizontal: indent ? 32 : 16,
        backgroundColor: checked ? theme.checkedBg : theme.checkBg,
        borderRadius: 10,
        marginBottom: 6,
        borderWidth: 1,
        borderColor: checked ? theme.primary : theme.border,
      },
      componentId: id,
      activeOpacity: 0.7,
    },
      React.createElement(View, {
        style: {
          width: 24, height: 24, borderRadius: 6, borderWidth: 2,
          borderColor: checked ? theme.primary : theme.textMuted,
          backgroundColor: checked ? theme.primary : 'transparent',
          alignItems: 'center', justifyContent: 'center',
          marginRight: 12, marginTop: 1, flexShrink: 0,
        }
      },
        checked ? React.createElement(Ionicons, { name: 'checkmark', size: 14, color: '#FFFFFF' }) : null
      ),
      React.createElement(View, { style: { flex: 1 } },
        React.createElement(Text, {
          style: { fontSize: 15, color: checked ? theme.primary : theme.textPrimary, fontWeight: checked ? '600' : '400', lineHeight: 22 }
        }, label),
        subLabel ? React.createElement(Text, { style: { fontSize: 13, color: theme.textMuted, marginTop: 2, fontStyle: 'italic' } }, subLabel) : null
      )
    );
  };
  // @end:CheckItem

  // @section:SectionHeader @depends:[theme]
  var SectionHeader = function(props) {
    var icon = props.icon;
    var title = props.title;
    var subtitle = props.subtitle;
    var theme = props.theme;
    var progress = props.progress;
    var total = props.total;
    return React.createElement(View, {
      style: {
        flexDirection: 'row', alignItems: 'center',
        backgroundColor: theme.primary, borderRadius: 14, padding: 16,
        marginBottom: 12, marginHorizontal: 0,
      },
      componentId: 'section-header-' + title
    },
      React.createElement(Text, { style: { fontSize: 28, marginRight: 10 } }, icon),
      React.createElement(View, { style: { flex: 1 } },
        React.createElement(Text, { style: { fontSize: 18, fontWeight: '700', color: '#FFFFFF', letterSpacing: 0.3 } }, title),
        subtitle ? React.createElement(Text, { style: { fontSize: 13, color: 'rgba(255,255,255,0.8)', marginTop: 2 } }, subtitle) : null
      ),
      (progress !== undefined && total !== undefined) ? React.createElement(View, { style: { alignItems: 'center' } },
        React.createElement(Text, { style: { fontSize: 20, fontWeight: '800', color: ACCENT } }, progress + '/' + total),
        React.createElement(Text, { style: { fontSize: 11, color: 'rgba(255,255,255,0.75)' } }, 'done')
      ) : null
    );
  };
  // @end:SectionHeader

  // @section:VerseCard @depends:[theme]
  var VerseCard = function(props) {
    var verse = props.verse;
    var theme = props.theme;
    var onShare = props.onShare;
    return React.createElement(View, {
      style: {
        backgroundColor: theme.card, borderRadius: 16, padding: 20,
        borderLeftWidth: 5, borderLeftColor: ACCENT,
        shadowColor: '#000', shadowOffset: { width: 0, height: 2 },
        shadowOpacity: 0.08, shadowRadius: 8, elevation: 3, marginBottom: 12,
      },
      componentId: 'verse-card'
    },
      React.createElement(View, { style: { flexDirection: 'row', justifyContent: 'space-between', alignItems: 'flex-start', marginBottom: 10 } },
        React.createElement(View, { style: { flex: 1 } },
          React.createElement(Text, { style: { fontSize: 11, fontWeight: '700', color: ACCENT, letterSpacing: 1.2, textTransform: 'uppercase', marginBottom: 4 } }, 'This Week\'s Verse'),
          React.createElement(Text, { style: { fontSize: 11, color: theme.textMuted, letterSpacing: 0.5 } }, verse.theme)
        ),
        onShare ? React.createElement(TouchableOpacity, {
          onPress: onShare,
          style: { padding: 6, backgroundColor: theme.background, borderRadius: 8 },
          componentId: 'share-verse-btn'
        },
          React.createElement(Ionicons, { name: 'share-social-outline', size: 18, color: theme.primary })
        ) : null
      ),
      React.createElement(Text, { style: { fontSize: 16, fontStyle: 'italic', color: theme.textPrimary, lineHeight: 26, fontWeight: '400', marginBottom: 10 } },
        '\u201C' + verse.text + '\u201D'
      ),
      React.createElement(Text, { style: { fontSize: 14, fontWeight: '700', color: theme.primary, textAlign: 'right' } }, '\u2014 ' + verse.ref),
      verse.prompt ? React.createElement(View, {
        style: { marginTop: 12, paddingTop: 12, borderTopWidth: 1, borderTopColor: theme.border }
      },
        React.createElement(Text, { style: { fontSize: 12, fontWeight: '700', color: theme.textSecondary, letterSpacing: 0.5, marginBottom: 4 } }, 'REFLECTION'),
        React.createElement(Text, { style: { fontSize: 13, color: theme.textSecondary, lineHeight: 20, fontStyle: 'italic' } }, verse.prompt)
      ) : null
    );
  };
  // @end:VerseCard

  // @section:ProgressRing @depends:[theme]
  var ProgressRing = function(props) {
    var progress = props.progress;
    var total = props.total;
    var label = props.label;
    var color = props.color;
    var theme = props.theme;
    var pct = total > 0 ? Math.round((progress / total) * 100) : 0;
    return React.createElement(View, {
      style: { alignItems: 'center', width: 80 },
      componentId: 'progress-ring-' + label
    },
      React.createElement(View, {
        style: {
          width: 64, height: 64, borderRadius: 32, borderWidth: 6,
          borderColor: color, backgroundColor: pct >= 100 ? color + '22' : theme.card,
          alignItems: 'center', justifyContent: 'center',
          borderTopColor: pct >= 100 ? color : color,
          borderRightColor: pct >= 50 ? color : theme.border,
          borderBottomColor: pct >= 75 ? color : theme.border,
          borderLeftColor: pct >= 25 ? color : theme.border,
        }
      },
        React.createElement(Text, { style: { fontSize: 14, fontWeight: '800', color: pct >= 100 ? color : theme.textPrimary } }, pct + '%')
      ),
      React.createElement(Text, { style: { fontSize: 11, color: theme.textSecondary, marginTop: 6, fontWeight: '600', textAlign: 'center' } }, label)
    );
  };
  // @end:ProgressRing

  // @section:TraitPickerModal @depends:[static-data,CheckItem]
  var TraitPickerModal = function(props) {
    var visible = props.visible;
    var onClose = props.onClose;
    var onSelect = props.onSelect;
    var selected = props.selected;
    var theme = props.theme;
    var insetsTop = props.insetsTop;
    var insetsBottom = props.insetsBottom;
    var baseHeight = (Platform.OS === 'web' && typeof window !== 'undefined' && window.__thunkablePhoneFrameHeight) || Dimensions.get('window').height;
    var sheetHeight = Math.round(baseHeight * 0.72);
    return React.createElement(Modal, {
      visible: visible, animationType: 'slide', transparent: true, onRequestClose: onClose
    },
      React.createElement(View, { style: { flex: 1, justifyContent: 'flex-end', backgroundColor: 'rgba(0,0,0,0.5)' } },
        React.createElement(View, {
          style: { height: sheetHeight, backgroundColor: theme.card, borderTopLeftRadius: 24, borderTopRightRadius: 24, paddingBottom: insetsBottom + 16 },
        },
          React.createElement(View, { style: { alignItems: 'center', paddingVertical: 12 } },
            React.createElement(View, { style: { width: 40, height: 4, borderRadius: 2, backgroundColor: theme.border } })
          ),
          React.createElement(Text, { style: { fontSize: 18, fontWeight: '700', color: theme.textPrimary, textAlign: 'center', paddingBottom: 12, paddingHorizontal: 20 } }, 'Choose Today\'s Christlike Trait'),
          React.createElement(ScrollView, { style: { flex: 1, paddingHorizontal: 16 } },
            CHRISTLIKE_TRAITS.map(function(trait, idx) {
              var isSel = selected === trait;
              return React.createElement(TouchableOpacity, {
                key: trait, onPress: function() { onSelect(trait); onClose(); },
                style: {
                  flexDirection: 'row', alignItems: 'center', paddingVertical: 14,
                  paddingHorizontal: 16, marginBottom: 8, borderRadius: 12,
                  backgroundColor: isSel ? theme.primary + '22' : theme.checkBg,
                  borderWidth: 1.5, borderColor: isSel ? theme.primary : theme.border,
                },
                componentId: 'trait-option-' + idx
              },
                React.createElement(View, {
                  style: {
                    width: 22, height: 22, borderRadius: 11, borderWidth: 2,
                    borderColor: isSel ? theme.primary : theme.textMuted,
                    backgroundColor: isSel ? theme.primary : 'transparent',
                    alignItems: 'center', justifyContent: 'center', marginRight: 12
                  }
                },
                  isSel ? React.createElement(Ionicons, { name: 'checkmark', size: 12, color: '#FFF' }) : null
                ),
                React.createElement(Text, { style: { fontSize: 16, color: isSel ? theme.primary : theme.textPrimary, fontWeight: isSel ? '700' : '400' } }, trait)
              );
            })
          )
        )
      )
    );
  };
  // @end:TraitPickerModal

  // @section:HomeScreen @depends:[ThemeContext,shared-state,VerseCard,ProgressRing,audio-setup,styles]
  var HomeScreen = function(props) {
    var navigation = props.navigation;
    var themeCtx = useTheme();
    var theme = themeCtx.theme;
    var shared = useShared();
    var audioCtx = useAudioCtx();
    var shareHook = useShare();
    var shareText = shareHook.share;
    var insets = useSafeAreaInsets();
    var scrollBottomPadding = Platform.OS === 'web' ? WEB_TAB_MENU_PADDING : (TAB_MENU_HEIGHT + insets.bottom + SCROLL_EXTRA_PADDING);
    var verse = getCurrentWeekVerse();
    var today = shared.today;
    var d = new Date();
    var dayNames = ['Sunday','Monday','Tuesday','Wednesday','Thursday','Friday','Saturday'];
    var monthNames = ['January','February','March','April','May','June','July','August','September','October','November','December'];
    var dateStr = dayNames[d.getDay()] + ', ' + monthNames[d.getMonth()] + ' ' + d.getDate();
    var totalProgress = shared.morningProgress + shared.daytimeProgress + shared.eveningProgress;
    var totalPossible = shared.morningTotal + shared.daytimeTotal + shared.eveningTotal;
    var totalPct = totalPossible > 0 ? Math.round((totalProgress / totalPossible) * 100) : 0;
    var handleShare = useCallback(function() {
      shareText({ message: '\u201C' + verse.text + '\u201D \u2014 ' + verse.ref + '\n\nTheme: ' + verse.theme + '\n\nShared from Disciplined Disciple \u271D' }).catch(function() {});
    }, [verse]);
    var disciplineResults = useQuery('daily_disciplines');
    var disciplinesData = disciplineResults.data;
    var streak = useMemo(function() {
      if (!disciplinesData || disciplinesData.length === 0) return 0;
      var sorted = disciplinesData.slice().sort(function(a, b) {
        return b.date > a.date ? 1 : -1;
      });
      var count = 0;
      var checkDate = new Date();
      for (var i = 0; i < sorted.length; i++) {
        var dStr = checkDate.getFullYear() + '-' + ((checkDate.getMonth()+1) < 10 ? '0' : '') + (checkDate.getMonth()+1) + '-' + (checkDate.getDate() < 10 ? '0' : '') + checkDate.getDate();
        if (sorted[i].date === dStr && (sorted[i].morning_completed || sorted[i].evening_completed)) {
          count++;
          checkDate.setDate(checkDate.getDate() - 1);
        } else {
          break;
        }
      }
      return count;
    }, [disciplinesData]);
    return React.createElement(View, { style: { flex: 1, backgroundColor: theme.background } },
      React.createElement(StatusBar, { backgroundColor: PRIMARY_DARK, barStyle: 'light-content' }),
      React.createElement(View, {
        style: {
          backgroundColor: theme.primary, paddingTop: insets.top + 12, paddingBottom: 20, paddingHorizontal: 20,
        },
        componentId: 'home-header'
      },
        React.createElement(View, { style: { flexDirection: 'row', justifyContent: 'space-between', alignItems: 'flex-start' } },
          React.createElement(View, { style: { flex: 1 } },
            React.createElement(Text, { style: { fontSize: 22, fontWeight: '800', color: '#FFFFFF', letterSpacing: 0.5 } }, 'Disciplined Disciple'),
            React.createElement(Text, { style: { fontSize: 13, color: 'rgba(255,255,255,0.75)', marginTop: 2 } }, dateStr)
          ),
          React.createElement(View, { style: { alignItems: 'center' } },
            React.createElement(View, {
              style: { backgroundColor: ACCENT, borderRadius: 14, paddingHorizontal: 14, paddingVertical: 8, alignItems: 'center' },
              componentId: 'streak-badge'
            },
              React.createElement(Text, { style: { fontSize: 22, fontWeight: '900', color: PRIMARY_DARK } }, streak + '\uD83D\uDD25'),
              React.createElement(Text, { style: { fontSize: 10, color: PRIMARY_DARK, fontWeight: '700' } }, 'DAY STREAK')
            )
          )
        ),
        React.createElement(View, {
          style: { backgroundColor: 'rgba(255,255,255,0.12)', borderRadius: 12, padding: 14, marginTop: 16 },
          componentId: 'mission-card'
        },
          React.createElement(Text, { style: { fontSize: 11, fontWeight: '700', color: ACCENT_LIGHT, letterSpacing: 1.2, textTransform: 'uppercase', marginBottom: 6 } }, 'My Daily Mission'),
          React.createElement(Text, { style: { fontSize: 15, color: '#FFFFFF', lineHeight: 24, fontStyle: 'italic', textAlign: 'center', fontWeight: '500' } },
            'Know Christ. \u2022 Become like Christ. \u2022 Make Christ known.'
          )
        )
      ),
      React.createElement(ScrollView, {
        style: { flex: 1 },
        contentContainerStyle: { paddingTop: 16, paddingHorizontal: 16, paddingBottom: scrollBottomPadding },
        showsVerticalScrollIndicator: false,
      },
        React.createElement(VerseCard, { verse: verse, theme: theme, onShare: handleShare }),
        React.createElement(View, {
          style: {
            backgroundColor: theme.card, borderRadius: 16, padding: 16, marginBottom: 12,
            shadowColor: '#000', shadowOffset: { width: 0, height: 2 }, shadowOpacity: 0.06, shadowRadius: 6, elevation: 2,
          },
          componentId: 'progress-summary-card'
        },
          React.createElement(View, { style: { flexDirection: 'row', justifyContent: 'space-between', alignItems: 'center', marginBottom: 14 } },
            React.createElement(Text, { style: { fontSize: 16, fontWeight: '700', color: theme.textPrimary } }, 'Today\'s Progress'),
            React.createElement(View, {
              style: { backgroundColor: totalPct >= 100 ? SUCCESS + '22' : theme.background, borderRadius: 20, paddingHorizontal: 12, paddingVertical: 4 }
            },
              React.createElement(Text, { style: { fontSize: 13, fontWeight: '700', color: totalPct >= 100 ? SUCCESS : theme.primary } }, totalPct + '%')
            )
          ),
          React.createElement(View, { style: { flexDirection: 'row', justifyContent: 'space-around' } },
            React.createElement(ProgressRing, { progress: shared.morningProgress, total: shared.morningTotal, label: 'Morning', color: ACCENT, theme: theme }),
            React.createElement(ProgressRing, { progress: shared.daytimeProgress, total: shared.daytimeTotal, label: 'Daytime', color: theme.primary, theme: theme }),
            React.createElement(ProgressRing, { progress: shared.eveningProgress, total: shared.eveningTotal, label: 'Evening', color: SUCCESS, theme: theme })
          )
        ),
        React.createElement(View, {
          style: { flexDirection: 'row', gap: 10 },
          componentId: 'quick-nav-row'
        },
          React.createElement(TouchableOpacity, {
            onPress: function() { navigation.navigate('Morning'); },
            style: { flex: 1, backgroundColor: theme.primary, borderRadius: 14, padding: 16, alignItems: 'center' },
            componentId: 'go-morning-btn'
          },
            React.createElement(Text, { style: { fontSize: 24 } }, '\uD83C\uDF05'),
            React.createElement(Text, { style: { fontSize: 13, fontWeight: '700', color: '#FFF', marginTop: 6 } }, 'Morning')
          ),
          React.createElement(TouchableOpacity, {
            onPress: function() { navigation.navigate('Daily'); },
            style: { flex: 1, backgroundColor: '#ED8936', borderRadius: 14, padding: 16, alignItems: 'center' },
            componentId: 'go-daily-btn'
          },
            React.createElement(Text, { style: { fontSize: 24 } }, '\u2600\uFE0F'),
            React.createElement(Text, { style: { fontSize: 13, fontWeight: '700', color: '#FFF', marginTop: 6 } }, 'Day & Eve')
          ),
          React.createElement(TouchableOpacity, {
            onPress: function() { navigation.navigate('Weekly'); },
            style: { flex: 1, backgroundColor: SUCCESS, borderRadius: 14, padding: 16, alignItems: 'center' },
            componentId: 'go-weekly-btn'
          },
            React.createElement(Text, { style: { fontSize: 24 } }, '\uD83D\uDCD6'),
            React.createElement(Text, { style: { fontSize: 13, fontWeight: '700', color: '#FFF', marginTop: 6 } }, 'Weekly')
          )
        ),
        React.createElement(View, { style: { height: 8 } })
      )
    );
  };
  // @end:HomeScreen

  // @section:MorningScreen @depends:[ThemeContext,shared-state,SectionHeader,CheckItem,TraitPickerModal,VerseCard,styles]
  var MorningScreen = function(props) {
    var themeCtx = useTheme();
    var theme = themeCtx.theme;
    var shared = useShared();
    var insets = useSafeAreaInsets();
    var ms = shared.morningState;
    var setMs = shared.setMorningState;
    var traitModalState = useState(false);
    var showTraitModal = traitModalState[0];
    var setShowTraitModal = traitModalState[1];
    var scrollBottomPadding = Platform.OS === 'web' ? WEB_TAB_MENU_PADDING : (TAB_MENU_HEIGHT + insets.bottom + SCROLL_EXTRA_PADDING);
    var verse = getCurrentWeekVerse();
    var toggle = useCallback(function(field) {
      setMs(function(prev) {
        var next = Object.assign({}, prev);
        next[field] = !prev[field];
        return next;
      });
    }, [setMs]);
    var setTrait = useCallback(function(trait) {
      setMs(function(prev) { return Object.assign({}, prev, { traitChosen: trait }); });
    }, [setMs]);
    var setNotes = useCallback(function(text) {
      setMs(function(prev) { return Object.assign({}, prev, { morningNotes: text }); });
    }, [setMs]);
    if (!ms) return React.createElement(ActivityIndicator, { style: { flex: 1 }, color: theme.primary, componentId: 'morning-loading' });
    return React.createElement(View, { style: { flex: 1, backgroundColor: theme.background } },
      React.createElement(StatusBar, { backgroundColor: PRIMARY_DARK, barStyle: 'light-content' }),
      React.createElement(View, {
        style: { backgroundColor: theme.primary, paddingTop: insets.top + 8, paddingBottom: 16, paddingHorizontal: 20, flexDirection: 'row', alignItems: 'center' },
        componentId: 'morning-header-bar'
      },
        React.createElement(Text, { style: { fontSize: 22, marginRight: 10 } }, '\uD83C\uDF05'),
        React.createElement(View, { style: { flex: 1 } },
          React.createElement(Text, { style: { fontSize: 18, fontWeight: '800', color: '#FFF' } }, 'Morning Discipline'),
          React.createElement(Text, { style: { fontSize: 12, color: 'rgba(255,255,255,0.75)' } }, 'Before the Day Begins')
        ),
        React.createElement(Text, { style: { fontSize: 14, fontWeight: '700', color: ACCENT } }, shared.morningProgress + '/' + shared.morningTotal)
      ),
      React.createElement(ScrollView, {
        style: { flex: 1 },
        contentContainerStyle: { paddingTop: 16, paddingHorizontal: 16, paddingBottom: scrollBottomPadding },
        showsVerticalScrollIndicator: false,
        keyboardShouldPersistTaps: 'handled',
      },
        React.createElement(VerseCard, { verse: verse, theme: theme, onShare: null }),
        React.createElement(View, { style: { marginBottom: 8 } },
          React.createElement(Text, { style: { fontSize: 13, fontWeight: '700', color: theme.textMuted, letterSpacing: 0.8, textTransform: 'uppercase', marginBottom: 8, marginLeft: 4 } }, 'Offer & Scripture'),
          React.createElement(CheckItem, { id: 'check-day-offered', checked: ms.dayOffered, onToggle: function() { toggle('dayOffered'); }, label: 'Offer my day to God in prayer', theme: theme }),
          React.createElement(CheckItem, { id: 'check-scripture', checked: ms.scriptureRead, onToggle: function() { toggle('scriptureRead'); }, label: 'Read one chapter of Scripture', theme: theme })
        ),
        React.createElement(View, { style: { marginBottom: 8 } },
          React.createElement(Text, { style: { fontSize: 13, fontWeight: '700', color: theme.textMuted, letterSpacing: 0.8, textTransform: 'uppercase', marginBottom: 8, marginLeft: 4 } }, 'Scripture Questions'),
          React.createElement(CheckItem, { id: 'check-q-god', checked: ms.questionGod, onToggle: function() { toggle('questionGod'); }, label: 'What does this teach me about God?', theme: theme, indent: true }),
          React.createElement(CheckItem, { id: 'check-q-people', checked: ms.questionPeople, onToggle: function() { toggle('questionPeople'); }, label: 'What does this teach me about people?', theme: theme, indent: true }),
          React.createElement(CheckItem, { id: 'check-q-obey', checked: ms.questionObey, onToggle: function() { toggle('questionObey'); }, label: 'What should I obey today?', theme: theme, indent: true }),
          React.createElement(CheckItem, { id: 'check-q-share', checked: ms.questionShare, onToggle: function() { toggle('questionShare'); }, label: 'Who might need this truth?', theme: theme, indent: true })
        ),
        React.createElement(View, { style: { marginBottom: 8 } },
          React.createElement(Text, { style: { fontSize: 13, fontWeight: '700', color: theme.textMuted, letterSpacing: 0.8, textTransform: 'uppercase', marginBottom: 8, marginLeft: 4 } }, 'Verse Memorization'),
          React.createElement(CheckItem, { id: 'check-verse', checked: ms.verseReview, onToggle: function() { toggle('verseReview'); }, label: 'Memorize or review this week\'s verse', subLabel: verse.ref, theme: theme })
        ),
        React.createElement(View, { style: { marginBottom: 8 } },
          React.createElement(Text, { style: { fontSize: 13, fontWeight: '700', color: theme.textMuted, letterSpacing: 0.8, textTransform: 'uppercase', marginBottom: 8, marginLeft: 4 } }, 'Prayer (ACTS)'),
          React.createElement(CheckItem, { id: 'check-adoration', checked: ms.actsAdoration, onToggle: function() { toggle('actsAdoration'); }, label: 'Adoration', subLabel: 'Praise God for who He is', theme: theme, indent: true }),
          React.createElement(CheckItem, { id: 'check-confession', checked: ms.actsConfession, onToggle: function() { toggle('actsConfession'); }, label: 'Confession', subLabel: 'Acknowledge sin and receive forgiveness', theme: theme, indent: true }),
          React.createElement(CheckItem, { id: 'check-thanksgiving', checked: ms.actsThanksgiving, onToggle: function() { toggle('actsThanksgiving'); }, label: 'Thanksgiving', subLabel: 'Thank God for His blessings', theme: theme, indent: true }),
          React.createElement(CheckItem, { id: 'check-supplication', checked: ms.actsSupplication, onToggle: function() { toggle('actsSupplication'); }, label: 'Supplication', subLabel: 'Bring your requests before God', theme: theme, indent: true })
        ),
        React.createElement(View, { style: { marginBottom: 8 } },
          React.createElement(Text, { style: { fontSize: 13, fontWeight: '700', color: theme.textMuted, letterSpacing: 0.8, textTransform: 'uppercase', marginBottom: 8, marginLeft: 4 } }, 'Christlike Trait'),
          React.createElement(TouchableOpacity, {
            onPress: function() { setShowTraitModal(true); },
            style: {
              flexDirection: 'row', alignItems: 'center', padding: 16,
              backgroundColor: ms.traitChosen ? theme.primary + '18' : theme.checkBg,
              borderRadius: 10, borderWidth: 1.5,
              borderColor: ms.traitChosen ? theme.primary : theme.border, marginBottom: 6,
            },
            componentId: 'choose-trait-btn'
          },
            React.createElement(View, {
              style: {
                width: 24, height: 24, borderRadius: 6, borderWidth: 2,
                borderColor: ms.traitChosen ? theme.primary : theme.textMuted,
                backgroundColor: ms.traitChosen ? theme.primary : 'transparent',
                alignItems: 'center', justifyContent: 'center', marginRight: 12,
              }
            },
              ms.traitChosen ? React.createElement(Ionicons, { name: 'checkmark', size: 14, color: '#FFF' }) : null
            ),
            React.createElement(View, { style: { flex: 1 } },
              React.createElement(Text, { style: { fontSize: 15, color: ms.traitChosen ? theme.primary : theme.textMuted, fontWeight: ms.traitChosen ? '600' : '400' } },
                ms.traitChosen ? 'Practicing: ' + ms.traitChosen : 'Choose one Christlike trait to practice today'
              )
            ),
            React.createElement(Ionicons, { name: 'chevron-forward', size: 18, color: theme.textMuted })
          )
        ),
        React.createElement(View, { style: { marginBottom: 8 } },
          React.createElement(Text, { style: { fontSize: 13, fontWeight: '700', color: theme.textMuted, letterSpacing: 0.8, textTransform: 'uppercase', marginBottom: 8, marginLeft: 4 } }, 'Morning Notes'),
          React.createElement(TextInput, {
            value: ms.morningNotes || '',
            onChangeText: setNotes,
            placeholder: 'What is God saying to you this morning?',
            placeholderTextColor: theme.textMuted,
            multiline: true, numberOfLines: 4, textAlignVertical: 'top',
            style: {
              backgroundColor: theme.card, borderRadius: 12, padding: 14,
              fontSize: 15, color: theme.textPrimary, borderWidth: 1, borderColor: theme.border,
              minHeight: 100, lineHeight: 22,
            },
            componentId: 'morning-notes-input'
          })
        ),
        React.createElement(View, { style: { height: 8 } })
      ),
      React.createElement(TraitPickerModal, {
        visible: showTraitModal, onClose: function() { setShowTraitModal(false); },
        onSelect: setTrait, selected: ms.traitChosen || '',
        theme: theme, insetsTop: insets.top, insetsBottom: insets.bottom
      })
    );
  };
  // @end:MorningScreen

  // @section:DailyEveningScreen @depends:[ThemeContext,shared-state,SectionHeader,CheckItem,styles]
  var DailyEveningScreen = function(props) {
    var themeCtx = useTheme();
    var theme = themeCtx.theme;
    var shared = useShared();
    var insets = useSafeAreaInsets();
    var tabState = useState('daytime');
    var activeTab = tabState[0];
    var setActiveTab = tabState[1];
    var ds = shared.daytimeState;
    var setDs = shared.setDaytimeState;
    var es = shared.eveningState;
    var setEs = shared.setEveningState;
    var mutDiscipline = useMutation('daily_disciplines', 'insert');
    var mutateDisc = mutDiscipline.mutate;
    var scrollBottomPadding = Platform.OS === 'web' ? WEB_TAB_MENU_PADDING : (TAB_MENU_HEIGHT + insets.bottom + SCROLL_EXTRA_PADDING);
    var toggleDay = useCallback(function(field) {
      setDs(function(prev) {
        var next = Object.assign({}, prev);
        next[field] = !prev[field];
        return next;
      });
    }, [setDs]);
    var toggleEve = useCallback(function(field) {
      setEs(function(prev) {
        var next = Object.assign({}, prev);
        next[field] = !prev[field];
        return next;
      });
    }, [setEs]);
    var setJournal = useCallback(function(text) {
      setEs(function(prev) { return Object.assign({}, prev, { eveningJournal: text }); });
    }, [setEs]);
    var setDayNotes = useCallback(function(text) {
      setDs(function(prev) { return Object.assign({}, prev, { daytimeNotes: text }); });
    }, [setDs]);
    var handleSaveEvening = useCallback(function() {
      if (!es || !shared.today) return;
      var weekNum = shared.weekNum;
      mutateDisc({
        date: shared.today,
        morning_completed: !!(shared.morningState && shared.morningState.completed),
        morning_notes: shared.morningState ? shared.morningState.morningNotes : '',
        daytime_practices_notes: ds ? ds.daytimeNotes : '',
        evening_completed: true,
        evening_journal: es.eveningJournal || '',
        streak_count: 1,
        christlike_trait_selected: shared.morningState ? shared.morningState.traitChosen : '',
        week_number: weekNum,
      }).then(function() {
        setEs(function(prev) { return Object.assign({}, prev, { completed: true }); });
        Platform.OS === 'web' ? window.alert('Evening reflection saved! \u271D Well done.') : Alert.alert('Saved!', 'Evening reflection saved! Well done, faithful disciple.');
      }).catch(function(err) {
        Platform.OS === 'web' ? window.alert('Could not save: ' + err.message) : Alert.alert('Error', err.message);
      });
    }, [es, ds, shared.today, shared.morningState, shared.weekNum, mutateDisc, setEs]);
    if (!ds || !es) return React.createElement(ActivityIndicator, { style: { flex: 1 }, color: theme.primary, componentId: 'daily-loading' });
    return React.createElement(View, { style: { flex: 1, backgroundColor: theme.background } },
      React.createElement(StatusBar, { backgroundColor: PRIMARY_DARK, barStyle: 'light-content' }),
      React.createElement(View, {
        style: { backgroundColor: theme.primary, paddingTop: insets.top + 8, paddingBottom: 0, paddingHorizontal: 20 },
        componentId: 'daily-header-bar'
      },
        React.createElement(View, { style: { flexDirection: 'row', alignItems: 'center', paddingBottom: 12 } },
          React.createElement(Text, { style: { fontSize: 20, marginRight: 10 } }, activeTab === 'daytime' ? '\u2600\uFE0F' : '\uD83C\uDF19'),
          React.createElement(View, { style: { flex: 1 } },
            React.createElement(Text, { style: { fontSize: 18, fontWeight: '800', color: '#FFF' } }, activeTab === 'daytime' ? 'Throughout the Day' : 'Evening Reflection'),
            React.createElement(Text, { style: { fontSize: 12, color: 'rgba(255,255,255,0.75)' } }, activeTab === 'daytime' ? 'Living for Christ' : 'End of Day')
          ),
          React.createElement(Text, { style: { fontSize: 14, fontWeight: '700', color: ACCENT } },
            activeTab === 'daytime' ? (shared.daytimeProgress + '/' + shared.daytimeTotal) : (shared.eveningProgress + '/' + shared.eveningTotal)
          )
        ),
        React.createElement(View, {
          style: { flexDirection: 'row', backgroundColor: 'rgba(0,0,0,0.2)', borderRadius: 12, padding: 4, marginBottom: 0 },
          componentId: 'segment-control'
        },
          React.createElement(TouchableOpacity, {
            onPress: function() { setActiveTab('daytime'); },
            style: {
              flex: 1, paddingVertical: 8, borderRadius: 9, alignItems: 'center',
              backgroundColor: activeTab === 'daytime' ? '#FFFFFF' : 'transparent',
            },
            componentId: 'tab-daytime'
          },
            React.createElement(Text, { style: { fontSize: 13, fontWeight: '700', color: activeTab === 'daytime' ? theme.primary : 'rgba(255,255,255,0.8)' } }, '\u2600\uFE0F Daytime')
          ),
          React.createElement(TouchableOpacity, {
            onPress: function() { setActiveTab('evening'); },
            style: {
              flex: 1, paddingVertical: 8, borderRadius: 9, alignItems: 'center',
              backgroundColor: activeTab === 'evening' ? '#FFFFFF' : 'transparent',
            },
            componentId: 'tab-evening'
          },
            React.createElement(Text, { style: { fontSize: 13, fontWeight: '700', color: activeTab === 'evening' ? theme.primary : 'rgba(255,255,255,0.8)' } }, '\uD83C\uDF19 Evening')
          )
        )
      ),
      React.createElement(ScrollView, {
        style: { flex: 1 },
        contentContainerStyle: { paddingTop: 16, paddingHorizontal: 16, paddingBottom: scrollBottomPadding },
        showsVerticalScrollIndicator: false,
        keyboardShouldPersistTaps: 'handled',
      },
        activeTab === 'daytime' ? React.createElement(View, { componentId: 'daytime-content' },
          React.createElement(View, {
            style: { backgroundColor: theme.card, borderRadius: 14, padding: 14, marginBottom: 12, borderLeftWidth: 4, borderLeftColor: '#ED8936' },
            componentId: 'daytime-prayer-banner'
          },
            React.createElement(Text, { style: { fontSize: 13, fontWeight: '700', color: '#ED8936', marginBottom: 4 } }, 'PAUSE PRAYER'),
            React.createElement(Text, { style: { fontSize: 15, fontStyle: 'italic', color: theme.textPrimary } }, '"Jesus, help me notice You."')
          ),
          React.createElement(View, { style: { marginBottom: 8 } },
            React.createElement(Text, { style: { fontSize: 13, fontWeight: '700', color: theme.textMuted, letterSpacing: 0.8, textTransform: 'uppercase', marginBottom: 8, marginLeft: 4 } }, 'Prayer Pauses'),
            React.createElement(CheckItem, { id: 'check-pause', checked: ds.pausePrayer, onToggle: function() { toggleDay('pausePrayer'); }, label: 'Pause every few hours and pray', subLabel: '"Jesus, help me notice You."', theme: theme }),
            React.createElement(CheckItem, { id: 'check-meal', checked: ds.mealPrayer, onToggle: function() { toggleDay('mealPrayer'); }, label: 'Pray before each meal', subLabel: '"Lord, strengthen me to love You and serve others."', theme: theme })
          ),
          React.createElement(View, { style: { marginBottom: 8 } },
            React.createElement(Text, { style: { fontSize: 13, fontWeight: '700', color: theme.textMuted, letterSpacing: 0.8, textTransform: 'uppercase', marginBottom: 8, marginLeft: 4 } }, 'Christlike Living'),
            React.createElement(CheckItem, { id: 'check-conv', checked: ds.difficultConv, onToggle: function() { toggleDay('difficultConv'); }, label: 'Ask before difficult conversations', subLabel: '"How would Jesus respond?"', theme: theme }),
            React.createElement(CheckItem, { id: 'check-kind', checked: ds.kindness, onToggle: function() { toggleDay('kindness'); }, label: 'Show intentional kindness to one person', theme: theme }),
            React.createElement(CheckItem, { id: 'check-encourage', checked: ds.encouragement, onToggle: function() { toggleDay('encouragement'); }, label: 'Encourage one person', theme: theme }),
            React.createElement(CheckItem, { id: 'check-share', checked: ds.shareFaith, onToggle: function() { toggleDay('shareFaith'); }, label: 'Look for one opportunity to speak about Jesus', theme: theme })
          ),
          React.createElement(View, { style: { marginBottom: 8 } },
            React.createElement(Text, { style: { fontSize: 13, fontWeight: '700', color: theme.textMuted, letterSpacing: 0.8, textTransform: 'uppercase', marginBottom: 8, marginLeft: 4 } }, 'Spiritual Practices'),
            React.createElement(CheckItem, { id: 'check-verse-day', checked: ds.practiceVerse, onToggle: function() { toggleDay('practiceVerse'); }, label: 'Practice today\'s memory verse', theme: theme }),
            React.createElement(CheckItem, { id: 'check-thanks', checked: ds.thanksgiving, onToggle: function() { toggleDay('thanksgiving'); }, label: 'Give thanks whenever something good happens', theme: theme })
          ),
          React.createElement(View, { style: { marginBottom: 8 } },
            React.createElement(Text, { style: { fontSize: 13, fontWeight: '700', color: theme.textMuted, letterSpacing: 0.8, textTransform: 'uppercase', marginBottom: 8, marginLeft: 4 } }, 'Daytime Notes'),
            React.createElement(TextInput, {
              value: ds.daytimeNotes || '', onChangeText: setDayNotes,
              placeholder: 'How did you notice God at work today?',
              placeholderTextColor: theme.textMuted,
              multiline: true, numberOfLines: 3, textAlignVertical: 'top',
              style: { backgroundColor: theme.card, borderRadius: 12, padding: 14, fontSize: 15, color: theme.textPrimary, borderWidth: 1, borderColor: theme.border, minHeight: 80, lineHeight: 22 },
              componentId: 'daytime-notes-input'
            })
          )
        ) : React.createElement(View, { componentId: 'evening-content' },
          React.createElement(View, { style: { marginBottom: 8 } },
            React.createElement(Text, { style: { fontSize: 13, fontWeight: '700', color: theme.textMuted, letterSpacing: 0.8, textTransform: 'uppercase', marginBottom: 8, marginLeft: 4 } }, 'Evening Scripture'),
            React.createElement(CheckItem, { id: 'check-psalm', checked: es.psalmRead, onToggle: function() { toggleEve('psalmRead'); }, label: 'Read one Psalm or another portion of Scripture', theme: theme })
          ),
          React.createElement(View, { style: { marginBottom: 8 } },
            React.createElement(Text, { style: { fontSize: 13, fontWeight: '700', color: theme.textMuted, letterSpacing: 0.8, textTransform: 'uppercase', marginBottom: 8, marginLeft: 4 } }, 'Evening Journal'),
            React.createElement(CheckItem, { id: 'check-j-god', checked: es.journalGodSaw, onToggle: function() { toggleEve('journalGodSaw'); }, label: 'Where did I see God today?', theme: theme, indent: true }),
            React.createElement(CheckItem, { id: 'check-j-obey', checked: es.journalObeyed, onToggle: function() { toggleEve('journalObeyed'); }, label: 'Where did I obey?', theme: theme, indent: true }),
            React.createElement(CheckItem, { id: 'check-j-fail', checked: es.journalFailed, onToggle: function() { toggleEve('journalFailed'); }, label: 'Where did I fail?', theme: theme, indent: true }),
            React.createElement(CheckItem, { id: 'check-j-confess', checked: es.journalConfess, onToggle: function() { toggleEve('journalConfess'); }, label: 'What do I need to confess?', theme: theme, indent: true }),
            React.createElement(CheckItem, { id: 'check-j-love', checked: es.journalLoved, onToggle: function() { toggleEve('journalLoved'); }, label: 'Who did I love well?', theme: theme, indent: true }),
            React.createElement(CheckItem, { id: 'check-j-teach', checked: es.journalTeaching, onToggle: function() { toggleEve('journalTeaching'); }, label: 'What is God teaching me?', theme: theme, indent: true })
          ),
          React.createElement(View, { style: { marginBottom: 8 } },
            React.createElement(Text, { style: { fontSize: 13, fontWeight: '700', color: theme.textMuted, letterSpacing: 0.8, textTransform: 'uppercase', marginBottom: 8, marginLeft: 4 } }, 'Journal Entry'),
            React.createElement(TextInput, {
              value: es.eveningJournal || '', onChangeText: setJournal,
              placeholder: 'Write your evening reflections here... Where did you see God? What is He teaching you?',
              placeholderTextColor: theme.textMuted,
              multiline: true, numberOfLines: 6, textAlignVertical: 'top',
              style: { backgroundColor: theme.card, borderRadius: 12, padding: 14, fontSize: 15, color: theme.textPrimary, borderWidth: 1, borderColor: theme.border, minHeight: 160, lineHeight: 22 },
              componentId: 'evening-journal-input'
            })
          ),
          React.createElement(View, { style: { marginBottom: 8 } },
            React.createElement(Text, { style: { fontSize: 13, fontWeight: '700', color: theme.textMuted, letterSpacing: 0.8, textTransform: 'uppercase', marginBottom: 8, marginLeft: 4 } }, 'Closing'),
            React.createElement(CheckItem, { id: 'check-bed-pray', checked: es.bedPrayer, onToggle: function() { toggleEve('bedPrayer'); }, label: 'Pray before bed', theme: theme }),
            React.createElement(CheckItem, { id: 'check-gratitude', checked: es.gratitude, onToggle: function() { toggleEve('gratitude'); }, label: 'End the day with gratitude instead of worry', theme: theme })
          ),
          React.createElement(TouchableOpacity, {
            onPress: handleSaveEvening,
            style: {
              backgroundColor: es.completed ? SUCCESS : theme.primary, borderRadius: 14,
              padding: 18, alignItems: 'center', marginBottom: 8,
              flexDirection: 'row', justifyContent: 'center',
            },
            componentId: 'save-evening-btn'
          },
            React.createElement(Ionicons, { name: es.completed ? 'checkmark-circle' : 'save-outline', size: 20, color: '#FFF', style: { marginRight: 8 } }),
            React.createElement(Text, { style: { fontSize: 16, fontWeight: '700', color: '#FFF' } }, es.completed ? 'Day Saved \u271D' : 'Save Today\'s Reflection')
          )
        ),
        React.createElement(View, { style: { height: 8 } })
      )
    );
  };
  // @end:DailyEveningScreen

  // @section:WeeklyScreen @depends:[ThemeContext,shared-state,VerseCard,CheckItem,styles]
  var WeeklyScreen = function(props) {
    var themeCtx = useTheme();
    var theme = themeCtx.theme;
    var shared = useShared();
    var shareHook = useShare();
    var shareText = shareHook.share;
    var insets = useSafeAreaInsets();
    var ws = shared.weeklyState;
    var setWs = shared.setWeeklyState;
    var scrollBottomPadding = Platform.OS === 'web' ? WEB_TAB_MENU_PADDING : (TAB_MENU_HEIGHT + insets.bottom + SCROLL_EXTRA_PADDING);
    var verse = getCurrentWeekVerse();
    var toggleWeek = useCallback(function(field) {
      setWs(function(prev) {
        var next = Object.assign({}, prev);
        next[field] = !prev[field];
        return next;
      });
    }, [setWs]);
    var weeklyFields = ['worship','aloneTime','fast','encourage','shareFaith','verseReview'];
    var weeklyDone = ws ? weeklyFields.filter(function(f) { return ws[f]; }).length : 0;
    var handleShareVerse = useCallback(function() {
      shareText({ message: 'This week\'s verse:\n\u201C' + verse.text + '\u201D\n\u2014 ' + verse.ref + '\n\nTheme: ' + verse.theme + '\n\nShared from Disciplined Disciple \u271D' }).catch(function() {});
    }, [verse]);
    var verseWordsState = useState(false);
    var showWords = verseWordsState[0];
    var setShowWords = verseWordsState[1];
    if (!ws) return React.createElement(ActivityIndicator, { style: { flex: 1 }, color: theme.primary, componentId: 'weekly-loading' });
    var verseWords = verse.text.split(' ');
    return React.createElement(View, { style: { flex: 1, backgroundColor: theme.background } },
      React.createElement(StatusBar, { backgroundColor: PRIMARY_DARK, barStyle: 'light-content' }),
      React.createElement(View, {
        style: { backgroundColor: theme.primary, paddingTop: insets.top + 8, paddingBottom: 16, paddingHorizontal: 20, flexDirection: 'row', alignItems: 'center' },
        componentId: 'weekly-header-bar'
      },
        React.createElement(Text, { style: { fontSize: 22, marginRight: 10 } }, '\uD83D\uDCD6'),
        React.createElement(View, { style: { flex: 1 } },
          React.createElement(Text, { style: { fontSize: 18, fontWeight: '800', color: '#FFF' } }, 'Weekly Practices'),
          React.createElement(Text, { style: { fontSize: 12, color: 'rgba(255,255,255,0.75)' } }, 'Week ' + (shared.weekNum) + ' \u2022 ' + verse.theme)
        ),
        React.createElement(Text, { style: { fontSize: 14, fontWeight: '700', color: ACCENT } }, weeklyDone + '/6')
      ),
      React.createElement(ScrollView, {
        style: { flex: 1 },
        contentContainerStyle: { paddingTop: 16, paddingHorizontal: 16, paddingBottom: scrollBottomPadding },
        showsVerticalScrollIndicator: false,
      },
        React.createElement(VerseCard, { verse: verse, theme: theme, onShare: handleShareVerse }),
        React.createElement(View, {
          style: { backgroundColor: theme.card, borderRadius: 16, padding: 16, marginBottom: 12, shadowColor: '#000', shadowOffset: { width: 0, height: 2 }, shadowOpacity: 0.06, shadowRadius: 6, elevation: 2 },
          componentId: 'verse-practice-card'
        },
          React.createElement(Text, { style: { fontSize: 15, fontWeight: '700', color: theme.textPrimary, marginBottom: 12 } }, '\uD83D\uDCDA Verse Practice'),
          React.createElement(TouchableOpacity, {
            onPress: function() { setShowWords(function(p) { return !p; }); },
            style: { backgroundColor: theme.background, borderRadius: 10, padding: 12, marginBottom: 10, borderWidth: 1, borderColor: theme.border },
            componentId: 'toggle-words-btn'
          },
            React.createElement(Text, { style: { fontSize: 13, color: theme.textSecondary, textAlign: 'center' } }, showWords ? 'Hide verse words' : 'Show verse words for memorization')
          ),
          showWords ? React.createElement(View, { style: { flexDirection: 'row', flexWrap: 'wrap', gap: 6 } },
            verseWords.map(function(word, idx) {
              return React.createElement(View, {
                key: String(idx),
                style: { backgroundColor: theme.primary + '18', borderRadius: 8, paddingHorizontal: 10, paddingVertical: 6, borderWidth: 1, borderColor: theme.primary + '40' }
              },
                React.createElement(Text, { style: { fontSize: 14, color: theme.primary, fontWeight: '500' } }, word)
              );
            })
          ) : null,
          React.createElement(View, {
            style: { backgroundColor: PRIMARY + '12', borderRadius: 10, padding: 12, marginTop: 8 }
          },
            React.createElement(Text, { style: { fontSize: 13, fontStyle: 'italic', color: theme.textPrimary, textAlign: 'center', lineHeight: 22 } },
              '\u201C' + verse.text + '\u201D'
            ),
            React.createElement(Text, { style: { fontSize: 12, fontWeight: '700', color: theme.primary, textAlign: 'right', marginTop: 4 } }, '\u2014 ' + verse.ref)
          )
        ),
        React.createElement(View, { style: { marginBottom: 8 } },
          React.createElement(Text, { style: { fontSize: 13, fontWeight: '700', color: theme.textMuted, letterSpacing: 0.8, textTransform: 'uppercase', marginBottom: 8, marginLeft: 4 } }, 'Weekly Checklist'),
          React.createElement(CheckItem, { id: 'check-worship', checked: ws.worship, onToggle: function() { toggleWeek('worship'); }, label: 'Worship with my church', theme: theme }),
          React.createElement(CheckItem, { id: 'check-alone', checked: ws.aloneTime, onToggle: function() { toggleWeek('aloneTime'); }, label: 'Spend one uninterrupted hour alone with God', theme: theme }),
          React.createElement(CheckItem, { id: 'check-fast', checked: ws.fast, onToggle: function() { toggleWeek('fast'); }, label: 'Fast from one meal', theme: theme }),
          React.createElement(CheckItem, { id: 'check-enc-out', checked: ws.encourage, onToggle: function() { toggleWeek('encourage'); }, label: 'Encourage someone outside my normal circle', theme: theme }),
          React.createElement(CheckItem, { id: 'check-share-week', checked: ws.shareFaith, onToggle: function() { toggleWeek('shareFaith'); }, label: 'Share my faith in some way', theme: theme }),
          React.createElement(CheckItem, { id: 'check-verse-review', checked: ws.verseReview, onToggle: function() { toggleWeek('verseReview'); }, label: 'Review my memory verse (' + verse.ref + ')', theme: theme })
        ),
        React.createElement(View, { style: { height: 8 } })
      )
    );
  };
  // @end:WeeklyScreen

  // @section:JournalHistoryModal @depends:[ThemeContext,styles]
  var JournalHistoryModal = function(props) {
    var visible = props.visible;
    var onClose = props.onClose;
    var theme = props.theme;
    var insetsTop = props.insetsTop;
    var insetsBottom = props.insetsBottom;
    var disciplinesResult = useQuery('daily_disciplines', {}, { column: 'date', ascending: false });
    var disciplinesData = disciplinesResult.data;
    var disciplinesLoading = disciplinesResult.loading;
    var baseHeight = (Platform.OS === 'web' && typeof window !== 'undefined' && window.__thunkablePhoneFrameHeight) || Dimensions.get('window').height;
    var sheetHeight = Math.round(baseHeight * 0.88);
    var entries = (disciplinesData && disciplinesData.length > 0) ? disciplinesData.filter(function(d) { return d.evening_journal && d.evening_journal.trim().length > 0; }) : [];
    return React.createElement(Modal, {
      visible: visible, animationType: 'slide', transparent: true, onRequestClose: onClose
    },
      React.createElement(View, { style: { flex: 1, justifyContent: 'flex-end', backgroundColor: 'rgba(0,0,0,0.5)' } },
        React.createElement(View, {
          style: { height: sheetHeight, backgroundColor: theme.card, borderTopLeftRadius: 24, borderTopRightRadius: 24, paddingBottom: insetsBottom + 16 }
        },
          React.createElement(View, { style: { flexDirection: 'row', alignItems: 'center', justifyContent: 'space-between', padding: 20 } },
            React.createElement(Text, { style: { fontSize: 18, fontWeight: '700', color: theme.textPrimary } }, '\uD83D\uDCDD Journal History'),
            React.createElement(TouchableOpacity, { onPress: onClose, componentId: 'close-journal-modal' },
              React.createElement(Ionicons, { name: 'close-circle', size: 28, color: theme.textMuted })
            )
          ),
          disciplinesLoading ? React.createElement(ActivityIndicator, { color: theme.primary, style: { flex: 1 }, componentId: 'journal-loading' }) :
            entries.length === 0 ?
              React.createElement(View, { style: { flex: 1, alignItems: 'center', justifyContent: 'center', padding: 32 } },
                React.createElement(Text, { style: { fontSize: 48, marginBottom: 12 } }, '\uD83D\uDCD3'),
                React.createElement(Text, { style: { fontSize: 16, color: theme.textMuted, textAlign: 'center' } }, 'No journal entries yet. Complete your evening reflection to save one!')
              ) :
              React.createElement(ScrollView, { style: { flex: 1, paddingHorizontal: 16 } },
                entries.map(function(entry) {
                  return React.createElement(View, {
                    key: entry.id || entry.date,
                    style: { backgroundColor: theme.background, borderRadius: 12, padding: 14, marginBottom: 10, borderLeftWidth: 3, borderLeftColor: theme.primary }
                  },
                    React.createElement(Text, { style: { fontSize: 12, fontWeight: '700', color: theme.primary, marginBottom: 6, letterSpacing: 0.5 } }, entry.date),
                    React.createElement(Text, { style: { fontSize: 14, color: theme.textPrimary, lineHeight: 22 } }, entry.evening_journal),
                    entry.christlike_trait_selected ? React.createElement(View, {
                      style: { marginTop: 8, backgroundColor: theme.primary + '18', borderRadius: 8, paddingHorizontal: 10, paddingVertical: 4, alignSelf: 'flex-start' }
                    },
                      React.createElement(Text, { style: { fontSize: 12, color: theme.primary, fontWeight: '600' } }, 'Trait: ' + entry.christlike_trait_selected)
                    ) : null
                  );
                })
              )
        )
      )
    );
  };
  // @end:JournalHistoryModal

  // @section:GrowthScreen @depends:[ThemeContext,shared-state,JournalHistoryModal,styles]
var GrowthScreen = function(props) {
    var themeCtx = useTheme();
    var theme = themeCtx.theme;
    var darkMode = themeCtx.darkMode;
    var toggleDark = themeCtx.toggleDarkMode;
    var shared = useShared();
    var insets = useSafeAreaInsets();
    var scrollBottomPadding = Platform.OS === 'web' ? WEB_TAB_MENU_PADDING : (TAB_MENU_HEIGHT + insets.bottom + SCROLL_EXTRA_PADDING);
    var journalModalState = useState(false);
    var showJournal = journalModalState[0];
    var setShowJournal = journalModalState[1];
    var ms = shared.monthlyState;
    var setMs = shared.setMonthlyState;
    var disciplinesResult = useQuery('daily_disciplines');
    var disciplinesData = disciplinesResult.data;
    var weeklyResult = useQuery('weekly_verses');
    var mutMonthly = useMutation('monthly_focus', 'insert');
    var mutateMonthly = mutMonthly.mutate;
    var totalDays = (disciplinesData && disciplinesData.length) || 0;
    var completedDays = (disciplinesData && disciplinesData.filter(function(d) { return d.evening_completed; }).length) || 0;
    var handleSaveMonthly = useCallback(function() {
      if (!ms || !ms.growthArea) {
        Platform.OS === 'web' ? window.alert('Please enter a growth area first.') : Alert.alert('Missing', 'Please enter a growth area.');
        return;
      }
      mutateMonthly({
        month_year: getMonthYear(),
        growth_area: ms.growthArea || '',
        focus_scripture: ms.scripture || '',
        focus_scripture_reference: ms.reference || '',
        reflection_notes: ms.notes || '',
      }).then(function() {
        Platform.OS === 'web' ? window.alert('Monthly focus saved!') : Alert.alert('Saved!', 'Your monthly focus has been saved.');
      }).catch(function(err) {
        Platform.OS === 'web' ? window.alert('Error: ' + err.message) : Alert.alert('Error', err.message);
      });
    }, [ms, mutateMonthly]);
    if (!ms) return React.createElement(ActivityIndicator, { style: { flex: 1 }, color: theme.primary, componentId: 'growth-loading' });
    return React.createElement(View, { style: { flex: 1, backgroundColor: theme.background } },
      React.createElement(StatusBar, { backgroundColor: PRIMARY_DARK, barStyle: 'light-content' }),
      React.createElement(View, {
        style: { backgroundColor: theme.primary, paddingTop: insets.top + 8, paddingBottom: 16, paddingHorizontal: 20, flexDirection: 'row', alignItems: 'center' },
        componentId: 'growth-header-bar'
      },
        React.createElement(Text, { style: { fontSize: 22, marginRight: 10 } }, '\uD83C\uDF31'),
        React.createElement(View, { style: { flex: 1 } },
          React.createElement(Text, { style: { fontSize: 18, fontWeight: '800', color: '#FFF' } }, 'Growth & Settings'),
          React.createElement(Text, { style: { fontSize: 12, color: 'rgba(255,255,255,0.75)' } }, 'Monthly Focus & Progress')
        )
      ),
      React.createElement(ScrollView, {
        style: { flex: 1 },
        contentContainerStyle: { paddingTop: 16, paddingHorizontal: 16, paddingBottom: scrollBottomPadding },
        showsVerticalScrollIndicator: false,
        keyboardShouldPersistTaps: 'handled',
      },
        React.createElement(View, {
          style: { backgroundColor: theme.card, borderRadius: 16, padding: 16, marginBottom: 12, shadowColor: '#000', shadowOffset: { width: 0, height: 2 }, shadowOpacity: 0.06, shadowRadius: 6, elevation: 2 },
          componentId: 'stats-card'
        },
          React.createElement(Text, { style: { fontSize: 16, fontWeight: '700', color: theme.textPrimary, marginBottom: 14 } }, '\uD83D\uDCC8 Spiritual Progress'),
          React.createElement(View, { style: { flexDirection: 'row', justifyContent: 'space-around' } },
            React.createElement(View, { style: { alignItems: 'center' } },
              React.createElement(Text, { style: { fontSize: 32, fontWeight: '900', color: theme.primary } }, String(totalDays)),
              React.createElement(Text, { style: { fontSize: 12, color: theme.textMuted, marginTop: 2 } }, 'Days Recorded')
            ),
            React.createElement(View, { style: { width: 1, backgroundColor: theme.border } }),
            React.createElement(View, { style: { alignItems: 'center' } },
              React.createElement(Text, { style: { fontSize: 32, fontWeight: '900', color: SUCCESS } }, String(completedDays)),
              React.createElement(Text, { style: { fontSize: 12, color: theme.textMuted, marginTop: 2 } }, 'Days Completed')
            ),
            React.createElement(View, { style: { width: 1, backgroundColor: theme.border } }),
            React.createElement(View, { style: { alignItems: 'center' } },
              React.createElement(Text, { style: { fontSize: 32, fontWeight: '900', color: ACCENT } },
                totalDays > 0 ? String(Math.round((completedDays / totalDays) * 100)) + '%' : '0%'
              ),
              React.createElement(Text, { style: { fontSize: 12, color: theme.textMuted, marginTop: 2 } }, 'Completion')
            )
          )
        ),
        React.createElement(TouchableOpacity, {
          onPress: function() { setShowJournal(true); },
          style: {
            backgroundColor: theme.card, borderRadius: 14, padding: 16, marginBottom: 12,
            flexDirection: 'row', alignItems: 'center',
            shadowColor: '#000', shadowOffset: { width: 0, height: 1 }, shadowOpacity: 0.05, shadowRadius: 4, elevation: 1,
          },
          componentId: 'open-journal-btn'
        },
          React.createElement(View, { style: { width: 44, height: 44, borderRadius: 12, backgroundColor: theme.primary + '18', alignItems: 'center', justifyContent: 'center', marginRight: 12 } },
            React.createElement(Text, { style: { fontSize: 22 } }, '\uD83D\uDCD3')
          ),
          React.createElement(View, { style: { flex: 1 } },
            React.createElement(Text, { style: { fontSize: 15, fontWeight: '700', color: theme.textPrimary } }, 'Journal History'),
            React.createElement(Text, { style: { fontSize: 13, color: theme.textMuted, marginTop: 2 } }, 'Review your past reflections')
          ),
          React.createElement(Ionicons, { name: 'chevron-forward', size: 20, color: theme.textMuted })
        ),
        React.createElement(View, {
          style: { backgroundColor: theme.card, borderRadius: 16, padding: 16, marginBottom: 12, shadowColor: '#000', shadowOffset: { width: 0, height: 2 }, shadowOpacity: 0.06, shadowRadius: 6, elevation: 2 },
          componentId: 'monthly-focus-card'
        },
          React.createElement(View, { style: { flexDirection: 'row', alignItems: 'center', marginBottom: 14 } },
            React.createElement(View, { style: { width: 40, height: 40, borderRadius: 10, backgroundColor: ACCENT + '22', alignItems: 'center', justifyContent: 'center', marginRight: 10 } },
              React.createElement(Text, { style: { fontSize: 20 } }, '\uD83C\uDFAF')
            ),
            React.createElement(View, { style: { flex: 1 } },
              React.createElement(Text, { style: { fontSize: 16, fontWeight: '700', color: theme.textPrimary } }, 'Monthly Focus'),
              React.createElement(Text, { style: { fontSize: 12, color: theme.textMuted } }, getMonthYear())
            )
          ),
          React.createElement(View, { style: { backgroundColor: theme.background, borderRadius: 12, padding: 12, marginBottom: 12, borderLeftWidth: 3, borderLeftColor: ACCENT } },
            React.createElement(Text, { style: { fontSize: 12, fontWeight: '700', color: ACCENT, letterSpacing: 0.5, marginBottom: 6, textTransform: 'uppercase' } }, 'Current Focus'),
            ms.growthArea ? React.createElement(Text, { style: { fontSize: 15, color: theme.textPrimary, fontWeight: '600', lineHeight: 22 } }, ms.growthArea) : React.createElement(Text, { style: { fontSize: 14, color: theme.textMuted, fontStyle: 'italic' } }, 'No growth area set yet')
          ),
          ms.scripture ? React.createElement(View, { style: { backgroundColor: PRIMARY + '12', borderRadius: 12, padding: 12, marginBottom: 12, borderLeftWidth: 3, borderLeftColor: theme.primary } },
            React.createElement(Text, { style: { fontSize: 13, fontStyle: 'italic', color: theme.textPrimary, lineHeight: 22, marginBottom: 6 } }, '\u201C' + ms.scripture + '\u201D'),
            React.createElement(Text, { style: { fontSize: 12, fontWeight: '700', color: theme.primary, textAlign: 'right' } }, '\u2014 ' + (ms.reference || 'Scripture'))
          ) : null,
          React.createElement(Text, { style: { fontSize: 12, fontWeight: '700', color: theme.textSecondary, letterSpacing: 0.5, marginBottom: 6, textTransform: 'uppercase' } }, 'This Month\'s Area of Growth'),
          React.createElement(TextInput, {
            value: ms.growthArea || '', onChangeText: function(t) { setMs(function(p) { return Object.assign({}, p, { growthArea: t }); }); },
            placeholder: 'e.g., Growing in humility and prayer',
            placeholderTextColor: theme.textMuted,
            style: { backgroundColor: theme.background, borderRadius: 10, padding: 12, fontSize: 15, color: theme.textPrimary, borderWidth: 1, borderColor: theme.border, marginBottom: 12 },
            componentId: 'monthly-growth-input'
          }),
          React.createElement(Text, { style: { fontSize: 12, fontWeight: '700', color: theme.textSecondary, letterSpacing: 0.5, marginBottom: 6, textTransform: 'uppercase' } }, 'Scripture for the Month'),
          React.createElement(TextInput, {
            value: ms.scripture || '', onChangeText: function(t) { setMs(function(p) { return Object.assign({}, p, { scripture: t }); }); },
            placeholder: 'Enter the Scripture text',
            placeholderTextColor: theme.textMuted,
            multiline: true, numberOfLines: 3, textAlignVertical: 'top',
            style: { backgroundColor: theme.background, borderRadius: 10, padding: 12, fontSize: 15, color: theme.textPrimary, borderWidth: 1, borderColor: theme.border, minHeight: 80, marginBottom: 8 },
            componentId: 'monthly-scripture-input'
          }),
          React.createElement(TextInput, {
            value: ms.reference || '', onChangeText: function(t) { setMs(function(p) { return Object.assign({}, p, { reference: t }); }); },
            placeholder: 'Reference (e.g., Romans 8:28)',
            placeholderTextColor: theme.textMuted,
            style: { backgroundColor: theme.background, borderRadius: 10, padding: 12, fontSize: 15, color: theme.textPrimary, borderWidth: 1, borderColor: theme.border, marginBottom: 8 },
            componentId: 'monthly-ref-input'
          }),
          React.createElement(Text, { style: { fontSize: 12, fontWeight: '700', color: theme.textSecondary, letterSpacing: 0.5, marginBottom: 6, textTransform: 'uppercase' } }, 'Reflection Notes'),
          React.createElement(TextInput, {
            value: ms.notes || '', onChangeText: function(t) { setMs(function(p) { return Object.assign({}, p, { notes: t }); }); },
            placeholder: 'How is God working in this area this month?',
            placeholderTextColor: theme.textMuted,
            multiline: true, numberOfLines: 4, textAlignVertical: 'top',
            style: { backgroundColor: theme.background, borderRadius: 10, padding: 12, fontSize: 15, color: theme.textPrimary, borderWidth: 1, borderColor: theme.border, minHeight: 100, marginBottom: 12 },
            componentId: 'monthly-notes-input'
          }),
          React.createElement(TouchableOpacity, {
            onPress: handleSaveMonthly,
            style: { backgroundColor: theme.primary, borderRadius: 12, padding: 16, alignItems: 'center', flexDirection: 'row', justifyContent: 'center' },
            componentId: 'save-monthly-btn'
          },
            React.createElement(Ionicons, { name: 'save-outline', size: 18, color: '#FFF', style: { marginRight: 8 } }),
            React.createElement(Text, { style: { fontSize: 15, fontWeight: '700', color: '#FFF' } }, 'Save Monthly Focus')
          )
        ),
        React.createElement(View, {
          style: { backgroundColor: theme.card, borderRadius: 16, padding: 16, marginBottom: 12, shadowColor: '#000', shadowOffset: { width: 0, height: 2 }, shadowOpacity: 0.06, shadowRadius: 6, elevation: 2 },
          componentId: 'settings-card'
        },
          React.createElement(Text, { style: { fontSize: 16, fontWeight: '700', color: theme.textPrimary, marginBottom: 14 } }, '\u2699\uFE0F Settings'),
          React.createElement(View, { style: { flexDirection: 'row', alignItems: 'center', justifyContent: 'space-between', paddingVertical: 10, borderBottomWidth: 1, borderBottomColor: theme.border } },
            React.createElement(View, { style: { flexDirection: 'row', alignItems: 'center' } },
              React.createElement(Ionicons, { name: 'moon-outline', size: 20, color: theme.textSecondary, style: { marginRight: 10 } }),
              React.createElement(Text, { style: { fontSize: 15, color: theme.textPrimary } }, 'Dark Mode')
            ),
            React.createElement(TouchableOpacity, {
              onPress: toggleDark,
              style: {
                width: 50, height: 28, borderRadius: 14,
                backgroundColor: darkMode ? theme.primary : theme.border,
                justifyContent: 'center', paddingHorizontal: 3,
              },
              componentId: 'dark-mode-toggle'
            },
              React.createElement(View, {
                style: {
                  width: 22, height: 22, borderRadius: 11, backgroundColor: '#FFF',
                  transform: [{ translateX: darkMode ? 22 : 0 }],
                  shadowColor: '#000', shadowOpacity: 0.2, shadowRadius: 2, elevation: 2,
                }
              })
            )
          ),
          React.createElement(View, {
            style: { marginTop: 16, backgroundColor: theme.background, borderRadius: 12, padding: 14, borderLeftWidth: 4, borderLeftColor: ACCENT }
          },
            React.createElement(Text, { style: { fontSize: 13, fontWeight: '700', color: ACCENT, marginBottom: 4 } }, 'DAILY MISSION'),
            React.createElement(Text, { style: { fontSize: 14, color: theme.textPrimary, lineHeight: 22, fontStyle: 'italic', textAlign: 'center' } },
              'Know Christ.\nBecome like Christ.\nMake Christ known.'
            ),
            React.createElement(View, { style: { marginTop: 10, flexDirection: 'row', justifyContent: 'center', gap: 6 } },
              React.createElement(View, { style: { backgroundColor: PRIMARY + '22', borderRadius: 20, paddingHorizontal: 12, paddingVertical: 4 } },
                React.createElement(Text, { style: { fontSize: 12, color: theme.primary, fontWeight: '700' } }, 'v1.0.0')
              ),
              React.createElement(View, { style: { backgroundColor: ACCENT + '22', borderRadius: 20, paddingHorizontal: 12, paddingVertical: 4 } },
                React.createElement(Text, { style: { fontSize: 12, color: ACCENT, fontWeight: '700' } }, '\u271D Disciplined Disciple')
              )
            )
          )
        ),
        React.createElement(View, { style: { height: 8 } })
      ),
      React.createElement(JournalHistoryModal, {
        visible: showJournal, onClose: function() { setShowJournal(false); },
        theme: theme, insetsTop: insets.top, insetsBottom: insets.bottom
      })
    );
  };
// @end:GrowthScreen

  // @section:TabNavigator @depends:[HomeScreen,MorningScreen,DailyEveningScreen,WeeklyScreen,GrowthScreen,navigation-setup]
  var TabNavigator = function() {
    var insets = useSafeAreaInsets();
    var themeCtx = useTheme();
    var theme = themeCtx.theme;
    var shared = useShared();
    var morningBadge = shared.morningProgress < shared.morningTotal ? (shared.morningTotal - shared.morningProgress) : 0;
    var eveningBadge = (shared.daytimeProgress + shared.eveningProgress) < (shared.daytimeTotal + shared.eveningTotal) ? (shared.daytimeTotal + shared.eveningTotal - shared.daytimeProgress - shared.eveningProgress) : 0;
    return React.createElement(View, { style: { flex: 1, width: '100%', height: '100%', overflow: 'hidden' } },
      React.createElement(Tab.Navigator, {
        screenOptions: {
          headerShown: false,
          tabBarStyle: {
            position: 'absolute', bottom: 0,
            height: Platform.OS === 'web' ? TAB_MENU_HEIGHT : TAB_MENU_HEIGHT + insets.bottom,
            paddingBottom: 0, borderTopWidth: 0,
            backgroundColor: theme.card,
            shadowColor: '#000', shadowOffset: { width: 0, height: -2 }, shadowOpacity: 0.08, shadowRadius: 8, elevation: 8,
          },
          tabBarItemStyle: { padding: 0 },
          tabBarActiveTintColor: theme.primary,
          tabBarInactiveTintColor: theme.textMuted,
          tabBarLabelStyle: { fontSize: 10, fontWeight: '700', marginBottom: 2 },
        }
      },
        React.createElement(Tab.Screen, {
          name: 'Home',
          component: HomeScreen,
          options: {
            tabBarLabel: 'Today',
            tabBarIcon: function(p) { return React.createElement(Ionicons, { name: p.focused ? 'home' : 'home-outline', size: 22, color: p.color }); }
          }
        }),
        React.createElement(Tab.Screen, {
          name: 'Morning',
          component: MorningScreen,
          options: {
            tabBarLabel: 'Morning',
            tabBarBadge: morningBadge > 0 ? morningBadge : undefined,
            tabBarBadgeStyle: { backgroundColor: ACCENT, color: PRIMARY_DARK, fontSize: 10, fontWeight: '700', minWidth: 18, height: 18 },
            tabBarIcon: function(p) { return React.createElement(Ionicons, { name: p.focused ? 'sunny' : 'sunny-outline', size: 22, color: p.color }); }
          }
        }),
        React.createElement(Tab.Screen, {
          name: 'Daily',
          component: DailyEveningScreen,
          options: {
            tabBarLabel: 'Day & Eve',
            tabBarBadge: eveningBadge > 0 ? eveningBadge : undefined,
            tabBarBadgeStyle: { backgroundColor: '#ED8936', color: '#FFF', fontSize: 10, fontWeight: '700', minWidth: 18, height: 18 },
            tabBarIcon: function(p) { return React.createElement(Ionicons, { name: p.focused ? 'partly-sunny' : 'partly-sunny-outline', size: 22, color: p.color }); }
          }
        }),
        React.createElement(Tab.Screen, {
          name: 'Weekly',
          component: WeeklyScreen,
          options: {
            tabBarLabel: 'Weekly',
            tabBarIcon: function(p) { return React.createElement(Ionicons, { name: p.focused ? 'book' : 'book-outline', size: 22, color: p.color }); }
          }
        }),
        React.createElement(Tab.Screen, {
          name: 'Growth',
          component: GrowthScreen,
          options: {
            tabBarLabel: 'Growth',
            tabBarIcon: function(p) { return React.createElement(Ionicons, { name: p.focused ? 'leaf' : 'leaf-outline', size: 22, color: p.color }); }
          }
        })
      )
    );
  };
  // @end:TabNavigator

  // @section:styles @depends:[theme]
  var styles = StyleSheet.create({
    container: { flex: 1 },
    flex: { flex: 1 },
  });
  // @end:styles

  // @section:return @depends:[ThemeProvider,SharedStateProvider,AudioProvider,TabNavigator]
  return React.createElement(ThemeProvider, null,
    React.createElement(SharedStateProvider, null,
      React.createElement(AudioProvider, null,
        React.createElement(View, { style: { flex: 1, width: '100%', height: '100%' } },
          React.createElement(StatusBar, { backgroundColor: PRIMARY_DARK, barStyle: 'light-content' }),
          React.createElement(TabNavigator)
        )
      )
    )
  );
  // @end:return
};
return ComponentFunction;
