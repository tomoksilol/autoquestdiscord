delete window.$;
let wpRequire = webpackChunkdiscord_app.push([[Symbol()], {}, r => r]);
webpackChunkdiscord_app.pop();

const modules = Object.values(wpRequire.c);
const QuestStore = modules.find(x => x?.exports?.A?.__proto?.getQuest)?.exports.A;
const GameStore = modules.find(x => x?.exports?.Ay?.getRunningGames)?.exports.Ay;
const StreamStore = modules.find(x => x?.exports?.A?.__proto?.getStreamerActiveStreamMetadata)?.exports.A;
const ChannelStore = modules.find(x => x?.exports?.A?.__proto?.getAllThreadsForParent)?.exports.A;
const GuildChannelStore = modules.find(x => x?.exports?.Ay?.getSFWDefaultChannel)?.exports.Ay;
const Dispatcher = modules.find(x => x?.exports?.h?.__proto?.flushWaitQueue)?.exports.h;
const Api = modules.find(x => x?.exports?.Bo?.get)?.exports.Bo;

const supported = ["WATCH_VIDEO", "PLAY_ON_DESKTOP", "STREAM_ON_DESKTOP", "PLAY_ACTIVITY", "WATCH_VIDEO_ON_MOBILE"];

let quests = [...QuestStore.quests.values()].filter(q => 
    q.userStatus?.enrolledAt && !q.userStatus?.completedAt && 
    new Date(q.config.expiresAt) > Date.now() &&
    supported.some(t => (q.config.taskConfig ?? q.config.taskConfigV2?.tasks ?? {})[t] != null)
);

const isDesktop = typeof DiscordNative !== "undefined";

if (quests.length === 0) {
    console.log("No active quests");
} else {
    const run = () => {
        const quest = quests.pop();
        if (!quest) return;

        const taskConfig = quest.config.taskConfig ?? quest.config.taskConfigV2;
        const task = supported.find(t => taskConfig.tasks[t] != null);
        const needed = taskConfig.tasks[task].target;
        let done = quest.userStatus?.progress?.[task]?.value ?? 0;
        const id = quest.id;
        const appId = quest.config.application.id;

        console.log("Completing quest");

        if (task === "WATCH_VIDEO" || task === "WATCH_VIDEO_ON_MOBILE") {
            const speed = 7;
            (async () => {
                while (done < needed) {
                    const step = Math.min(speed, needed - done);
                    await new Promise(r => setTimeout(r, step * 1000));
                    done += speed;
                    await Api.post({url: `/quests/${id}/video-progress`, body: {timestamp: Math.min(needed, done)}});
                }
                console.log("Quest completed");
                run();
            })();
        } else if (task === "PLAY_ON_DESKTOP" || task === "STREAM_ON_DESKTOP") {
            if (!isDesktop) {
                console.log("You need to use desktop app for completing that quest");
                run();
                return;
            }
            if (task === "PLAY_ON_DESKTOP") {
                Api.get({url: `/applications/public?application_ids=${appId}`}).then(res => {
                    const appData = res.body[0];
                    const exeName = appData.executables?.find(x => x.os === "win32")?.name?.replace(">", "") ?? appData.name.replace(/[\/\\:*?"<>|]/g, "");
                    const pid = Math.floor(Math.random() * 30000) + 1000;

                    const fakeGame = {
                        cmdLine: `C:\\Program Files\\${appData.name}\\${exeName}`,
                        exeName, exePath: `c:/program files/${appData.name.toLowerCase()}/${exeName}`,
                        hidden: false, isLauncher: false, id: appId, name: appData.name,
                        pid, pidPath: [pid], processName: appData.name, start: Date.now()
                    };

                    const origGames = GameStore.getRunningGames;
                    const origPid = GameStore.getGameForPID;
                    GameStore.getRunningGames = () => [fakeGame];
                    GameStore.getGameForPID = () => fakeGame;

                    Dispatcher.dispatch({type: "RUNNING_GAMES_CHANGE", removed: [], added: [fakeGame], games: [fakeGame]});

                    const onHeart = (data) => {
                        const progress = quest.config.configVersion === 1 ? data.userStatus.streamProgressSeconds : Math.floor(data.userStatus.progress.PLAY_ON_DESKTOP.value);
                        if (progress >= needed) {
                            GameStore.getRunningGames = origGames;
                            GameStore.getGameForPID = origPid;
                            Dispatcher.dispatch({type: "RUNNING_GAMES_CHANGE", removed: [fakeGame], added: [], games: []});
                            Dispatcher.unsubscribe("QUESTS_SEND_HEARTBEAT_SUCCESS", onHeart);
                            console.log("Quest completed");
                            run();
                        }
                    };
                    Dispatcher.subscribe("QUESTS_SEND_HEARTBEAT_SUCCESS", onHeart);
                });
            } else {
                const orig = StreamStore.getStreamerActiveStreamMetadata;
                StreamStore.getStreamerActiveStreamMetadata = () => ({id: appId, pid: Math.floor(Math.random() * 30000) + 1000, sourceName: null});

                const onHeart = (data) => {
                    const progress = quest.config.configVersion === 1 ? data.userStatus.streamProgressSeconds : Math.floor(data.userStatus.progress.STREAM_ON_DESKTOP.value);
                    if (progress >= needed) {
                        StreamStore.getStreamerActiveStreamMetadata = orig;
                        Dispatcher.unsubscribe("QUESTS_SEND_HEARTBEAT_SUCCESS", onHeart);
                        console.log("Quest completed");
                        run();
                    }
                };
                Dispatcher.subscribe("QUESTS_SEND_HEARTBEAT_SUCCESS", onHeart);
            }
        } else if (task === "PLAY_ACTIVITY") {
            const ch = ChannelStore.getSortedPrivateChannels()[0] || Object.values(GuildChannelStore.getAllGuilds()).find(g => g?.VOCAL?.length)?.VOCAL[0];
            const channelId = ch?.id || ch?.channel?.id;
            const streamKey = `call:${channelId}:1`;

            (async () => {
                while (true) {
                    const res = await Api.post({url: `/quests/${id}/heartbeat`, body: {stream_key: streamKey, terminal: false}});
                    const progress = res.body.progress.PLAY_ACTIVITY.value;
                    if (progress >= needed) {
                        await Api.post({url: `/quests/${id}/heartbeat`, body: {stream_key: streamKey, terminal: true}});
                        console.log("Quest completed");
                        run();
                        break;
                    }
                    await new Promise(r => setTimeout(r, 20000));
                }
            })();
        }
    };
    run();
}
