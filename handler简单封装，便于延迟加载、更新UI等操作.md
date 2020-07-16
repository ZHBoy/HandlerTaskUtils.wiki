```
package com.zhboy.wwz.base_library.utils;

import android.os.Handler;
import android.os.HandlerThread;
import android.os.Looper;
import android.os.Message;
import android.util.Log;

/**
 * @author zhou_hao
 * @date 2020-07-16
 * @description: Handler异步封装类
 */
public class HandlerTaskUtils {
    public static final String TAG = "HandlerTaskUtils";
    private Handler uiHandler = new Handler(Looper.getMainLooper());
    private HandlerThread b = new HandlerThread("APP Looper Thread");
    private Handler lazyHandler;
    private static volatile HandlerTaskUtils d = null;

    private HandlerTaskUtils() {
        this.b.start();

        while (this.b.getLooper() == null) {
            try {
                this.b.wait();
            } catch (InterruptedException var2) {
                Log.e("HandlerTaskUtils", "创建handlerThread错误：" + var2.getMessage());
            }
        }

        this.lazyHandler = new Handler(this.b.getLooper()) {
            public void handleMessage(Message message) {
                try {
                    super.handleMessage(message);
                } catch (Throwable var3) {
                    Log.d("HandlerTaskUtils", var3.getMessage());
                }

            }
        };
    }

    public static HandlerTaskUtils getInstance() {
        if (d == null) {
            Class var0 = HandlerTaskUtils.class;
            synchronized (HandlerTaskUtils.class) {
                if (d == null) {
                    d = new HandlerTaskUtils();
                }
            }
        }

        return d;
    }

    /**
     * 主要是刷新UI场景
     *
     * @param runnable Runnable
     */
    public void postUITask(Runnable runnable) {
        this.uiHandler.post(runnable);
    }

    /**
     * 延迟操作
     *
     * @param runnable Runnable
     */
    public void postHandlerTask(Runnable runnable) {
        this.lazyHandler.post(runnable);
    }

    /**
     * 延迟操作
     *
     * @param runnable Runnable
     * @param time     指定延迟毫秒数
     */
    public void postDelayTask(Runnable runnable, long time) {
        this.lazyHandler.postDelayed(runnable, time);
    }

    public void destroy() {
        if (this.uiHandler != null) {
            this.uiHandler.removeCallbacksAndMessages((Object) null);
            this.uiHandler = null;
        }

        if (this.lazyHandler != null) {
            this.lazyHandler.removeCallbacksAndMessages((Object) null);
            this.lazyHandler = null;
        }

        if (this.b != null) {
            this.b.quit();
        }

    }
}
```
**使用方式**
```
   HandlerTaskUtils.getInstance().postHandlerTask {
            //需要延迟加载的逻辑，比如在Application中延迟加载一些配置
        }
```
**释放资源**
```
HandlerTaskUtils.getInstance().destroy()
```